CSV files are exactly like simple spreadsheets in that they contain rows and columns, with each row describing an entry and each column describing a property. This page lists details on how to open them and on how to interpret them.

## Editors
Broadly speaking, there are three types of editors for CSV files: text editors, spreadsheet editors, and relational databases. **The recommended method is to use [SQLite Browser](https://sqlitebrowser.org/) to open the `.db` file from [the release](https://github.com/FWDekker/fo76-dumps/releases/latest).**

### Text editor
By far the simplest way is to use a text editor such as Microsoft Notepad, [Notepad++](https://notepad-plus-plus.org/), or [Sublime Text](https://www.sublimetext.com/). The last of these three is known for being able to handle large files very well. Programs such as [Microsoft Word](https://products.office.com/word) and [OpenOffice Writer](https://openoffice.org/) work as well, but will be very slow when working with larger files.

The major drawbacks of this approach are that it is not possible to sort or filter entries, and that rows containing large amounts of data cannot easily be browsed.

### Spreadsheet editor
<a href="https://user-images.githubusercontent.com/13442533/51598364-a7a9e800-1efd-11e9-9244-69b7bf578320.PNG">
<img src="https://user-images.githubusercontent.com/13442533/51598364-a7a9e800-1efd-11e9-9244-69b7bf578320.PNG" width="300" align="right"></a>

Another approach is to use a spreadsheet editor such as [Microsoft Excel](https://office.microsoft.com/en-us/excel) or [OpenOffice Calc](https://www.openoffice.org/). When a CSV is opened using a spreadsheet editor, the program will open an import dialog asking for a number of settings. The CSVs in this repository use a comma (`,`) as their separator, and the quotation marks (`"`) as text delimiters. Whether you include the first row with the column names is up to you.

After importing the CSV, you can apply filters to the data. For more information on how to do this, check [here for Microsoft Office](https://support.office.com/en-us/article/Filter-data-in-a-range-or-table-01832226-31b5-4568-8806-38c37dcc180e) or [here for OpenOffice Calc](https://wiki.openoffice.org/wiki/Documentation/OOo3_User_Guides/Calc_Guide/Filters).

A major drawback of this approach is that rows containing large amounts of data cannot easily be browsed.

### Relational database
A third option is to use a relational database such as [MySQL](https://www.mysql.com/), [PostgreSQL](https://postgresql.org/), or [SQLite](https://sqlite.org/). Relational databases have the advantage that they are very quick at searching through large files, and allow you to perform advanced queries if you know [how to write them](https://www.w3schools.com/sql/).

By far the easiest option is to use the [SQLite Browser](https://sqlitebrowser.org/), a user interface for relational databases which does not require any knowledge of databases or SQL. [This repository's releases](https://github.com/FWDekker/fo76-dumps/releases/) always have a `.db` file attached to them which can be opened by SQLite. Check the [SQLite Browser wiki](https://github.com/sqlitebrowser/sqlitebrowser/wiki) for more information on how to use SQLite Browser.

The `.db` files in the releases already have all CSV files imported into them. If you want, you can import more CSV files into the database. As with opening a CSV with a spreadsheet editor, there are several options when importing the file. Again, this repository uses commas (`,`) to separate values and quotation marks (`"`) as text delimiters. This time around, it is important that you indicate that the first row contains headers, as the column names will be treated as if they were regular values otherwise.

## Flattened lists
Each datum in a CSV file is represented as a single row. However, NPCs, for example, belong to multiple factions, so each row should contain a list of factions. This is achieved by "flattening" (or "serializing") the lists so that they can be put on a single row. These dumps make use of [JSON](https://www.json.org/) to do that. For example, a list containing the factions `human`, `vendor`, and `raider` will look like `["human", "vendor", "raider"]`.

<img src="https://user-images.githubusercontent.com/13442533/72666025-78459280-3a0e-11ea-814b-a335e5ab0bb2.png" width="300" align="right"></a>
When flattened lists become very long, it may be difficult to search for a particular piece of data. Luckily, because JSON is a well-recognized format, some editors can help you with this. As shown in the screenshot to the right, [SQLite Browser](https://sqlitebrowser.org/) can "unflatted" (or "deserialize") the list for you so that you can search through it quickly.

You can follow the following steps to enable this feature.
1. In the `Browse Data` view, click on the cell containing the flattened list.
2. Ensure that `View > Edit Database Cell` is _enabled_.
3. In the `Edit Database Cell`, change the `Mode` to `JSON`.
4. In the `Edit Database Cell`, enable `Auto-format`.