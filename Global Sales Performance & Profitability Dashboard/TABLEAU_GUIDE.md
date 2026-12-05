# Tableau implementation
1. Connect > Text File > data/global_sales_500.csv. Set Order_Date to Date; Sales, Profit and Discount to decimal; Quantity to whole number. Check nulls and duplicate Order_ID values. Set Country geographic role to Country/Region; drag Country onto Region to create a hierarchy.
2. Create calculated fields:
   - Total Sales: SUM([Sales])
   - Total Profit: SUM([Profit])
   - Profit Margin: IF SUM([Sales]) != 0 THEN SUM([Profit])/SUM([Sales]) END
   - AOV: SUM([Sales])/COUNTD([Order_ID])
   - YoY Growth: (SUM([Sales])-LOOKUP(SUM([Sales]),-1))/LOOKUP(SUM([Sales]),-1) (compute using ascending Year, retain prior year in view)
3. Create four KPI sheets using Text marks. Regional bar: Region on Rows, SUM(Sales) on Columns. Map: Country on Detail, Profit Margin on Color, Sales on Tooltip. Trend: continuous MONTH(Order_Date) on Columns, SUM(Sales) on Rows. Treemap: Product_Category on Color and Label, SUM(Sales) on Size. Scatter: SUM(Sales) on Columns, SUM(Profit) on Rows, Customer_Segment on Detail and Color. Heatmap: Country on Rows, Product_Category on Columns, Profit Margin on Color.
4. Create Float parameter Discount_Adjustment, range 0 to 0.20, step 0.01, percentage format. Adjusted Profit: SUM([Profit])-SUM([Sales])*[Discount_Adjustment]. Adjusted Sales: SUM([Sales])*(1-[Discount_Adjustment]). Show parameter.
5. Create dashboard, place KPIs on top, map and bar in middle, trend and treemap below; add scatter and heatmap. Show Year, Region, Product_Category, Customer_Segment filters and apply to all worksheets using this data source. Add region filter action (select; clearing shows all) and country highlight action.
6. Save workbook and publish to Tableau Public using your account. Only synthetic data should be published. Capture actual screenshots for your portfolio.
