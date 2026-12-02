# Odoo Studio — Rack Stock Column

## Purpose

Add a live **Rack Stock** column to Inventory → Reporting → Stock using Odoo Studio, without a custom module. The column shows physical stock in the main warehouse storage hierarchy, including reserved quantities, but excludes staging, receiving, trucks and other warehouses.

## 1. Verify the location hierarchy

Go to **Inventory → Configuration → Locations**. This implementation uses the following location rule:

| Location | Included? |
|---|---|
| `WH/Stock/Dry/DA-R1-C1-B` | Yes |
| Other internal descendants of `WH/Stock/` | Yes |
| `WH/Stock` itself | No |
| `WH/1. Bulk Staging` | No |
| `WH/2. Route Bulk Staging` | No |
| `WH/3. Truck` | No |
| `WH/Receiving Staging Area` | No |
| `WH/Input` | No |
| `CK/Stock` and `US/Stock` | No |

Confirm that all intended racks are descendants of `WH/Stock` and that no unwanted locations are under that hierarchy. The code matches the location path, not a dedicated rack classification.

## 2. Create the Studio field

1. Open **Inventory → Reporting → Stock**.
2. Open **Studio**.
3. Drag a **Decimal** field into the list immediately after **Free to Use**.
4. Set its label to **Rack Stock**.
5. Open the field's advanced technical properties (enable developer mode if needed; alternatively use Settings → Technical → Database Structure → Fields and locate the field).
6. Verify the following settings:

| Property | Value |
|---|---|
| Model | Product Variant (`product.product`) |
| Field name | `x_studio_rack_stock` |
| Field type | Float (Decimal in Studio) |
| Field label | Rack Stock |
| Required | Unchecked |
| Readonly | Checked |
| Stored | **Unchecked** |
| Indexed | Unchecked |
| Copied | Unchecked |
| Related Field Definition | Blank |

If Studio generates a different technical name, use that name consistently in the Python and XML below.

## 3. Configure the computed field

In **Advanced Properties**, enter the following in **Dependencies**:

```text
stock_quant_ids.quantity,stock_quant_ids.location_id
```

Enter the following in **Compute**:

```python
totals = self.env['stock.quant'].read_group(
    [
        ('product_id', 'in', self.ids),
        ('location_id.complete_name', '=like', 'WH/Stock/%'),
        ('location_id.usage', '=', 'internal')
    ],
    ['product_id', 'quantity:sum'],
    ['product_id'],
    lazy=False
)

rack_stock = {
    row['product_id'][0]: row['quantity']
    for row in totals
    if row['product_id']
}

for record in self:
    record['x_studio_rack_stock'] = rack_stock.get(
        record.id, 0.0
    )
```

Save, close Studio and refresh the Stock report.

**Important:** Leave Stored unchecked. During the original implementation, only the first product showed a calculated value while the other rows showed zero with Stored checked. A non-stored field calculates when read rather than relying on persisted values.

### How the calculation works

The code searches inventory quants for each product, filters to internal locations whose full path starts with `WH/Stock/`, and sums their physical quantities across lots and locations. It does not subtract reserved quantities.

## 4. Verify the result

Original test product: `[61-00041] Pan Coating, Aerosol Food Release (CASE)`.

| Location | On Hand | Reserved | Included in Rack Stock |
|---|---:|---:|---|
| WH/Stock/Dry/S-R1-C3-F (lot 1) | 30 | 0 | Yes |
| WH/Stock/Dry/S-R1-C3-F (lot 2) | 37 | 0 | Yes |
| WH/3. Truck | 2 | 2 | No |
| WH/Receiving Staging Area/DRY | 40 | 40 | No |
| Total | 109 | 42 | 67 cases |

Expected Stock report: On Hand = 109; Free to Use = 67; Rack Stock = 67. Free to Use and Rack Stock need not match for other products.

Use the **Locations** button to verify several products, including products with reserved rack inventory and products with no rack inventory.

## 5. Highlight Rack Stock quantities

1. Open the Stock report in Studio.
2. Open the list view's technical XML editor (in the original implementation, the base view was `product.product.stock.list`, external ID `stock.product_product_stock_tree`).
3. Open the **Inherited Views** tab.
4. Select **Odoo Studio: product.product.stock.list customization**.
5. In **Architecture**, locate the field `x_studio_rack_stock`.
6. Replace only its field element with the following XML, preserving any other existing attributes:

```xml
<field optional="show"
       name="x_studio_rack_stock"
       sum="Sum of Rack Stock"
       readonly="True"
       decoration-bf="True"
       decoration-success="x_studio_rack_stock > 0"
       decoration-danger="x_studio_rack_stock &lt;= 0"/>
```

The surrounding insertion in the inherited view should look like this:

```xml
<xpath expr="//field[@name='free_qty']" position="after">
    <field optional="show"
           name="x_studio_rack_stock"
           sum="Sum of Rack Stock"
           readonly="True"
           decoration-bf="True"
           decoration-success="x_studio_rack_stock > 0"
           decoration-danger="x_studio_rack_stock &lt;= 0"/>
</xpath>
```

Keep the existing `<data>` wrapper and all unrelated XPath blocks, including the Sales Price customization. Do not replace the entire architecture or modify the standard base view.

7. Click **Save**, close Studio and refresh the report.

Expected formatting:

- Positive quantities: bold green.
- Zero or negative quantities: bold red.
- The `sum` attribute retains the footer total for the list's applicable displayed records; it is not necessarily a grand total across all products.

The decorations style the numbers, not the entire column background. The color configuration was proposed in the original session; confirm its appearance after saving.

## 6. Troubleshooting and maintenance

| Issue | Action |
|---|---|
| Only one product shows a quantity | Verify Stored is unchecked, save and refresh. |
| Other users cannot see the column | Ask them to refresh first. This resolved the original visibility issue. If needed, check the optional-column selector and Studio group restrictions. |
| Column visible but values incorrect | Compare the product's Locations records against the location path filter; check user access to stock quants. |
| Rack field missing from base XML | Open the Studio inherited view, not the standard base view. |
| XML save error | Verify the technical field name and use `&lt;=` rather than a literal less-than sign in the attribute. |

## 7. Operational limitations

- Rack Stock is physical stock, not unreserved rack availability. For an available-only metric, subtract `reserved_quantity` from `quantity` for the same filtered quants and add `stock_quant_ids.reserved_quantity` to the dependencies.
- The calculation always targets the main warehouse path; it does not automatically follow the report's warehouse or historical-date filters.
- Non-stored fields may not support ordinary searching, grouping or sorting without additional implementation.
- The calculation performs a quant search per product. Test report performance in the sandbox before production deployment, especially with large product lists.
- Recheck the location path if warehouse locations are renamed or reorganized. Test with ordinary Inventory users as well as administrators.
