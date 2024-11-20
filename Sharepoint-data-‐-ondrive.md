let
    Source = Excel.Workbook(Web.Contents("https://inspirewellness-my.sharepoint.com/personal/psingh102_humana_com/Documents/KPI_Metrices/New%20folder/SAST%20Backup%20-%20Copy.xlsx"), null, true),
    Table1_Table = Source{[Item="Table1",Kind="Table"]}[Data],

    #"Changed Type1" = Table.TransformColumnTypes(Table1_Table,{{"Average Scan Time", type text}, {"createdAt - Copy.1", type date}}),
    #"Changed Type" = Table.TransformColumnTypes(#"Changed Type1",{{"createdAt - Copy.1", type date}, {"SAST Count", Int64.Type}, {"Min Date", type datetime}, {"Max Date", type datetime}, {"Average Scan Time", type any}}),
    #"Merged Queries" = Table.NestedJoin(#"Changed Type", {"createdAt - Copy.1"}, #"VITs (2)", {"MonthRange"}, "VITs (2)", JoinKind.LeftOuter),
    #"Expanded VITs (2)" = Table.ExpandTableColumn(#"Merged Queries", "VITs (2)", {"Count"}, {"Count"}),
    #"Sorted Rows" = Table.Sort(#"Expanded VITs (2)",{{"createdAt - Copy.1", Order.Ascending}}),
    #"Added Conditional Column" = Table.AddColumn(#"Sorted Rows", "flag", each if [SAST Count] = [Column1] then 1 else 0),
    #"Filtered Rows" = Table.SelectRows(#"Added Conditional Column", each ([flag] = 1)),
    #"Changed Type2" = Table.TransformColumnTypes(#"Filtered Rows",{{"Average Scan Time", type time}})
in
    #"Changed Type2"