SetupTestDataFile
    [Arguments]    ${filename}
    Open Excel    ${filename}    formatting_info=True
    Log    ${filename}

GetTestcaseData
    [Arguments]    ${sheetname}    ${testcasename}
    ${rcount}=    Get Row Count    ${sheetname}
    : FOR    ${row}    IN RANGE    1    ${rcount}
    \    ${stname}=    ExcelLibrary.Read Cell Data By Coordinates    ${sheetname}    0    ${row}
    \    Run Keyword If    '${stname}'=='${testcasename}'    CreateScalar    ${row}    ${sheetname}
    \    Run Keyword If    '${stname}'=='${testcasename}'    Exit For Loop

CreateScalar
    [Arguments]    ${RowNo}    ${SheetName}
    Log    row number is ${RowNo}
    ${ColCount}=    Get Column Count    ${SheetName}
    : FOR    ${Column}    IN RANGE    0    ${ColCount}
    \    ${ScalarName}=    Read Cell Data By Coordinates    ${SheetName}    ${Column}    0
    \    ${ScalarValue}=    Read Cell Data By Coordinates    ${SheetName}    ${Column}    ${RowNo}
    \    Set Suite Variable    ${${ScalarName}}    ${ScalarValue}