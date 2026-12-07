# Step 2: Variables, Constants, Data Types & Plain-English Algorithm

## 1. Constants, Variables & Data Types
In programming logic, a **constant** holds a fixed rule that stays unchanged during execution, while a **variable** stores a value that can change as each Peripheral Health Unit (PHU) medicine record is processed.

| Identifier | Kind | Data Type | Purpose in PHU Stock Monitoring |
| :--- | :--- | :--- | :--- |
| `MINIMUM_STOCK_THRESHOLD` | Constant | Integer | Fixed reorder trigger (`20` units); remaining stock at or below this flags a reorder from the District Medical Store (DMS). |
| `ZERO_STOCK` | Constant | Integer | Fixed zero level (`0` units); flags an urgent stockout. |
| `medicine_name` | Variable | String (Text) | Name of the clinic supply (e.g., `"Malaria ACT"`, `"ORS Sachets"`, `"Amoxicillin"`). |
| `opening_stock` | Variable | Integer | Stock count available at the start of the review period. |
| `quantity_received` | Variable | Integer | Units delivered from the DMS during the period. |
| `quantity_dispensed` | Variable | Integer | Units issued to patients during the period. |
| `available_stock` | Variable | Integer | Total stock before dispensing (`opening_stock + quantity_received`). |
| `remaining_stock` | Variable | Integer | Final stock after dispensing (`available_stock - quantity_dispensed`, never below `0`). |
| `stock_status` | Variable | String (Text) | Status alert (`"OUT OF STOCK - URGENT"`, `"LOW STOCK - REORDER FROM DMS"`, or `"OK"`). |
| `reorder_count` | Variable | Integer | Count of medicines requiring reorder during the current check. |

## 2. Step-by-Step Plain-English Algorithm
1. **Start** the PHU essential medicine stock check.
2. Set the fixed constants `MINIMUM_STOCK_THRESHOLD = 20` and `ZERO_STOCK = 0`, and initialize `reorder_count = 0`.
3. Prompt the nurse or Community Health Officer (CHO) to enter `medicine_name`, `opening_stock`, `quantity_received`, and `quantity_dispensed`.
4. Validate that `opening_stock`, `quantity_received`, and `quantity_dispensed` are non-negative whole numbers; if any value is less than `0`, display an input error message and request valid entries.
5. Calculate `available_stock = opening_stock + quantity_received`.
6. Check if `quantity_dispensed > available_stock`:
   * If **true**, set `remaining_stock = 0` and record a stock-shortage warning so stock never becomes negative.
   * If **false**, calculate `remaining_stock = available_stock - quantity_dispensed`.
7. Evaluate `remaining_stock` to set `stock_status`:
   * If `remaining_stock <= ZERO_STOCK`, set `stock_status = "OUT OF STOCK - URGENT"` and increment `reorder_count` by `1`.
   * Else if `remaining_stock <= MINIMUM_STOCK_THRESHOLD`, set `stock_status = "LOW STOCK - REORDER FROM DMS"` and increment `reorder_count` by `1`.
   * Else set `stock_status = "OK"`.
8. Display `medicine_name`, `remaining_stock`, and `stock_status` for the PHU stock record.
9. **Stop** the algorithm.
