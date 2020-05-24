## File Information

The three main files and their column names with associated meanings are given below. This is an excerpt from the M5 Competitors Guide document (Can be found in the Supplementals Folder or on the [M5 website](https://mofc.unic.ac.cy/m5-competition/)).

**File 1: “calendar.csv”**

Contains information about the dates the products are sold.
<ul>
    <li><b>date</b>: The date in a “y-m-d” format.</li>
    <li>**wm_yr_wk**: The id of the week the date belongs to.</li>
    <li>**weekday**: The type of the day (Saturday, Sunday, …, Friday).</li>
    <li>**wday**: The id of the weekday, starting from Saturday.</li>
    <li>**month**: The month of the date.</li>
    <li>**year**: The year of the date.</li>
    <li>**event_name_1**: If the date includes an event, the name of this event.</li>
    <li>**event_type_1**: If the date includes an event, the type of this event.</li>
    <li>**event_name_2**: If the date includes a second event, the name of this event.</li>
    <li>**event_type_2**: If the date includes a second event, the type of this event.</li>
    <li>**snap_CA, snap_TX, and snap_WI**: A binary variable (0 or 1) indicating whether the stores of CA, TX or WI allow SNAP  purchases on the examined date. 1 indicates that SNAP purchases are allowed.</li>
</ul>

**File 2: “sell_prices.csv”**

Contains information about the price of the products sold per store and date.
<ul>
    <li>**store_id**: The id of the store where the product is sold.</li>
    <li>**item_id**: The id of the product.</li>
    <li>**wm_yr_wk**: The id of the week.</li>
    <li>**sell_price**: The price of the product for the given week/store. The price is provided per week (average across seven days). If not available, this means that the product was not sold during the examined week. Note that although prices are constant at weekly basis, they may change through time (both training and test set).</li> 
</ul>

**File 3: “sales_train_validation.csv”**

Contains the historical daily unit sales data per product and store.
<ul>
    <li>**item_id**: The id of the product.</li>
    <li>**dept_id**: The id of the department the product belongs to.</li>
    <li>**cat_id**: The id of the category the product belongs to.</li>
    <li>**store_id**: The id of the store where the product is sold.</li>
    <li>**state_id**: The State where the store is located.</li>
    <li>**d_1, d_2, …, d_i, … d_1941**: The number of units sold at day i, starting from 2011-01-29. </li>
</ul>