1. ALTER table command doesn't support dropping columns or adding constraints

2. Create database and create table using our MS Access SQL
```System.Data.SQLite.SQLiteConnection.CreateFile(@"C:\Docs\fia_biosum\Docs\Reporting\attach.db");
using (System.Data.SQLite.SQLiteConnection con = new System.Data.SQLite.SQLiteConnection(@"data source=C:\Docs\fia_biosum\Docs\Reporting\attach.db"))
{
     using (System.Data.SQLite.SQLiteCommand com = new System.Data.SQLite.SQLiteCommand(con))
     {
          con.Open();
          com.CommandText = Tables.OptimizerScenarioResults.CreateHaulCostTableSQL("haul_costs");
          com.ExecuteNonQuery();
     }
}
```

3. Copy data from an Access to SQLITE table, assuming the table schema exists in SQLITE
```
string strHaulCosts = oAdo.getMDBConnString(@"C:\Docs\Biosum\Blue11_demo_588\optimizer\weighted_ptmod\db\optimizer_results.accdb", "", "");
string strSQL = "Select * from haul_costs;
DataTable dt = new DataTable();
using (OleDbDataAdapter da = new OleDbDataAdapter(strSQL, strHaulCosts))
{
    //tell it not to set rows to Unchanged
    da.AcceptChangesDuringFill = false;
    da.Fill(dt);
}

string LiteConnStr = @"data source=C:\Docs\fia_biosum\Docs\Reporting\attach.db";
using (System.Data.SQLite.SQLiteDataAdapter da = new System.Data.SQLite.SQLiteDataAdapter(strSQL, LiteConnStr))
{
    System.Data.SQLite.SQLiteCommandBuilder cb = new System.Data.SQLite.SQLiteCommandBuilder(da);
    da.InsertCommand = cb.GetInsertCommand();
    int rows = da.Update(dt);
}
```
