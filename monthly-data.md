let
    Source = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("ZZHLjcMwDER78TkB+JfEVoL030akUaxwsQcDBudxhqRer0tI5Enjelw8P03SVJt/g6734yszLWkhaZS+wNGLvAoLWQR7EaQIEregT1odK4WS+jZkpaLXxj+CVkcvglWhdviKasjikUhmHgWIWQkCIJIaAHoBVrPqJsjTcIm524/osyK2CfZvyJz1R+DAzvtUSZFwZSor4MoypJ0k+HKUJPRLaOhmWmJxmfUfs44nGjLuLHXMdxjbDyDSxvHBo4uPwmyfgQvCR8A0LYyCaULnMXGL1gqDLot+5rHtU7MwYZjJ2QvO3QoTmJDvrEgfuBgVpqGLPDZjaf7PBxMOV76Znd7nXu8P", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [#"mmm-yy" = _t, Scans = _t, #"Avg. Scan Time" = _t, #"Open VITs" = _t]),
    #"Changed Type" = Table.TransformColumnTypes(Source,{{"mmm-yy", type date}, {"Scans", Int64.Type}, {"Avg. Scan Time", type time}, {"Open VITs", Int64.Type}}),

    #"Appended Query" = Table.Combine({#"Changed Type", #"SAST Month Data_final"}),
    #"Duplicated Column" = Table.DuplicateColumn(#"Appended Query", "mmm-yy", "mmm-yy - Copy"),
    #"Extracted Year" = Table.TransformColumns(#"Duplicated Column",{{"mmm-yy - Copy", Date.Year, Int64.Type}}),
    #"Renamed Columns" = Table.RenameColumns(#"Extracted Year",{{"mmm-yy - Copy", "Year"}}),
    #"Duplicated Column1" = Table.DuplicateColumn(#"Renamed Columns", "mmm-yy", "mmm-yy - Copy"),
    #"Calculated Start of Month" = Table.TransformColumns(#"Duplicated Column1",{{"mmm-yy - Copy", Date.StartOfMonth, type date}}),
    #"Renamed Columns1" = Table.RenameColumns(#"Calculated Start of Month",{{"mmm-yy - Copy", "Month"}}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Renamed Columns1",{{"Avg. Scan Time", type time}}),
    #"Duplicated Column2" = Table.DuplicateColumn(#"Changed Type1", "Month", "Month - Copy"),
    #"Extracted Month" = Table.TransformColumns(#"Duplicated Column2",{{"Month - Copy", Date.Month, Int64.Type}}),
    #"Added Custom" = Table.AddColumn(#"Extracted Month", "Custom", each if [#"Month - Copy"]>=11 then [Year] +1  else [Year])
in
    #"Added Custom"