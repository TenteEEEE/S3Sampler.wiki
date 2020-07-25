1. Make your spreadsheet
1. Tool->Script Editor
1. Write the following code
```javascript
var ss = SpreadsheetApp.getActiveSpreadsheet();
var sh = ss.getSheetByName("specified sheet name"); // Please rewrite here

function csv_from_github(){
  var csv_url = "https://raw.githubusercontent.com/TenteEEEE/S3Sampler/master/database/song_db.csv";
  var response = UrlFetchApp.fetch(csv_url);
  var content = response.getContentText("UTF-8");
  var csv = Utilities.parseCsv(content);
  sh.getRange(1,1,csv.length,csv[0].length).setValues(csv);
  return;
}
```

If you want to update automatically, please set a trigger.