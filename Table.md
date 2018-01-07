# Description
- Displays tabular data on columns and rows.

# Features
- **Optional title** - The title row can be displayed or not. If the title is null, the title row is hidden.
- **Title horizontal alignment** - The title text can be aligned to left, center or right, inside the title row.
- **Optional column headers**
- **Optional border**
- **Custom border template** - Three types of borders are provided out-of-the-box: plus-minus (+---+), single-line (┌───┐), double-line (╔═══╗)
- **Data cell horizontal alignment** - At cell, row, column, table level.
- **Header cell horizontal alignment** - At cell, column, table level.

_**Obs**: when content is aligned to center and there is an odd number of spaces, the content is aligned slightly to the left._

# Todo
- Add data binding - Automatically generate columns and rows based on the property names.

# Example
```c#
Table table = new Table("Double-line Border");

table.Columns.Add(new Column("One"));
table.Columns.Add(new Column("Two"));
table.Columns.Add(new Column("Three"));
table.Columns.Add(new Column("Four"));

table.AddRow(new[] { "1,1", "1,2", "1,3", "1,4" });
table.AddRow(new[] { "2,1", "2,2", "2,3", "2,4" });
table.AddRow(new[] { "3,1", "3,2", "3,3", "3,4" });
table.AddRow(new[] { "4,1", "4,2", "4,3", "4,4" });

table.DrawLinesBetweenRows = true;
table.DisplayColumnHeaders = true;

table.Border = TableBorder.DoubleLineBorder;

CustomConsole.WriteLine(table.ToString());
```
```
╔══════════════════════════╗
║ Double-line Border       ║
╠═════╦═════╦═══════╦══════╣
║ One ║ Two ║ Three ║ Four ║
╠═════╬═════╬═══════╬══════╣
║ 1,1 ║ 1,2 ║ 1,3   ║ 1,4  ║
╠═════╬═════╬═══════╬══════╣
║ 2,1 ║ 2,2 ║ 2,3   ║ 2,4  ║
╠═════╬═════╬═══════╬══════╣
║ 3,1 ║ 3,2 ║ 3,3   ║ 3,4  ║
╠═════╬═════╬═══════╬══════╣
║ 4,1 ║ 4,2 ║ 4,3   ║ 4,4  ║
╚═════╩═════╩═══════╩══════╝
```