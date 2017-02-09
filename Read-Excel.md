Read Excel file in C#

First need to save the uploaded file

 IExcelDataReader reader = ExcelReaderFactory.CreateOpenXmlReader(GetFileStream(newFileLocation));
                    reader.IsFirstRowAsColumnNames = true;
                    DataSet dataset = reader.AsDataSet();