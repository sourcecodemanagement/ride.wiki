*** Settings ***
Library           Selenium2Library
Library           ExcelLibrary
Library           Collections
Library           String
Library           AutoItLibrary
Resource          Atomic.txt
Resource          ExcelDataSetup.txt

*** Keywords ***
Navigating till Snapshot
    Sleep    3
    Wait Until Element Is Visible    //*[@value="More >|"]    5
    Click Button    //*[@value="More >|"]
    Sleep    3
    Wait Until Element Is Visible    Xpath=(//*[contains(text(),'Snapshot')])[1]    3
    Click Element    Xpath=(//*[contains(text(),'Snapshot')])[1]
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_snapshotConfID']    3
    Click Element    //*[@name='_snapshotConfID']
    Sleep    3
    Wait Until Element Is Visible    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]    3
    Click Element    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]
    Wait Until Element Is Visible    //*[@value="Get Snapshots"]
    Click Element    //*[@value="Get Snapshots"]

storing date
    sleep    3
    ${date}=    Get Text    xpath=(//*[contains(text(),'- Generate Application Snapshot')]//parent::tr//parent::tbody//parent::table)//following-sibling::div[@class="QShow"]//tr[@align="middle"]//td[7]
    Set Suite Variable    ${date}
    log    ${date}

Clicking in Snapshot page and comparing values
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    #Navigating to customer page
    NavigatingToCustomerPage
    Runkeyword if    '${ListLength}'!='0'    listfromcustomerpage
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromcustomerpage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    #Verification of Fields not displayed
    Comment    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField

List from Excel
    @{list}=    Split String    ,    ${Fields To be verified}
    log list    @{list}

CurrentInfo
    Open Excel    C:\\manoj_updated\\servicecredit_Snapshot\\data\\ComC\\ENG\\ENG_Testdata.xls
    ${PageName}    Set Variable    Loan Information
    ${NoOfRows}    Get Row Count    Pages
    : FOR    ${var}    IN RANGE    0    ${NoOfRows}
    \    ${FIrstCol}    Read Cell Data By Coordinates    Pages    0    ${var}
    \    runkeyword if    '${FIrstCol}'=='${PageName}'    PutFiledValuesInList    Pages    ${var}

CurrentInfo_NoFields
    Open Excel    C:\\manoj_updated\\servicecredit_Snapshot\\data\\ComC\\ENG\\ENG_Testdata.xls
    ${PageName}    Set Variable    ${PageName_NoFields}
    ${NoOfRows}    Get Row Count    Pages
    : FOR    ${var}    IN RANGE    0    ${NoOfRows}
    \    ${FIrstCol}    Read Cell Data By Coordinates    Pages    0    ${var}
    \    runkeyword if    '${FIrstCol}'=='${PageName}'    PutFiledValuesInList_NoFields    Pages    ${var}

PutFiledValuesInList
    [Arguments]    ${Page}    ${RowNo}
    ${GetColCount}    Get Column Count    ${Page}
    @{listelements}    Create List
    : FOR    ${var}    IN RANGE    1    ${GetColCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${listelements}    ${cellValue}
    Log List    ${listelements}
    ${ListLength}    Get Length    ${listelements}
    Set Suite Variable    ${ListLength}
    Set Suite Variable    ${listelements}

PutFiledValuesInList_NoFields
    [Arguments]    ${Page}    ${RowNo}
    ${GetColCount}    Get Column Count    ${Page}
    @{listelementsNoField}    Create List
    : FOR    ${var}    IN RANGE    1    ${GetColCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${listelementsNoField}    ${cellValue}
    Log List    ${listelementsNoField}
    ${ListLengthNoField}    Get Length    ${listelementsNoField}
    Set Suite Variable    ${ListLengthNoField}
    Set Suite Variable    ${listelementsNoField}

ListfromSnapshot
    @{listnew}    Create List
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    ${var}=    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td[1])
    \    Append To List    ${listnew}    ${var}
    \    Comment    log    ${listnew}
    Set Suite Variable    ${listnew}
    [Return]    @{listnew}

ListfromCustomerPage
    sleep    3
    @{listfromcustomerpage}    Create List
    Select Finance Center Frame
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td)[1]    10
    \    ${var}    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td)[1]
    \    Append To List    ${listfromcustomerpage}    ${var}
    Set Suite Variable    ${listfromcustomerpage}
    Comment    log list    ${listfromcustomerpage}
    [Return]    @{listfromcustomerpage}

NavigatingToCustomerPage
    Select Navigation Frame
    sleep    3
    Wait Until Element Is Visible    xpath=(//*[@target="app_FinanceCenter"])[3]    6
    Click Element    xpath=(//*[@target="app_FinanceCenter"])[3]
    sleep    2

Verification_NoField
    Select Finance Center Frame
    : FOR    ${var}    IN    @{listelementsNoField}
    \    ${Boolean}    Run Keyword And Return Status    Page Should Not Contain    ${var}
    \    runkeyword if    '${Boolean}'=='False'    log    Element is present

SnapshotB_Navigation
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    5
    Click Element    //*[@id="trxdetails_link::1"]
    Sleep    3
    Wait Until Element Is Visible    //*[@value="More >|"]    5
    Click Element    //*[@value="More >|"]
    Sleep    4
    Wait Until Element Is Visible    Xpath=(//*[contains(text(),'Snapshot')])[1]    3
    Click Element    Xpath=(//*[contains(text(),'Snapshot')])[1]
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_snapshotConfID']    3
    Click Element    //*[@name='_snapshotConfID']
    Sleep    3
    Wait Until Element Is Visible    //*[contains(text(),'BPI Financial Transaction Snapshot / Aperçu trans. fin. BPI')]    3
    Click Element    //*[contains(text(),'BPI Financial Transaction Snapshot / Aperçu trans. fin. BPI')]
    Wait Until Element Is Visible    //*[@value="Get Snapshots"]
    Click Element    //*[@value="Get Snapshots"]

Clicking in Snapshot page and comparing values for Snapshot B

Actual Customer Rate Value validation

Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot A
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    #Navigating to loan deatils tab
    Navigating to Loan details page
    Runkeyword if    '${ListLength}'!='0'    list from Actual Customer
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromloanspage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    Comment    #Verification of Fields not displayed
    Comment    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField

list from Actual Customer
    sleep    3
    @{listfromloanspage}    Create List
    Select Finance Center Frame
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td)[1]    10
    \    ${var}    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td)[1]
    \    Append To List    ${listfromloanspage}    ${var}
    Set Suite Variable    ${listfromloanspage}
    Comment    log list    ${listfromcustomerpage}
    [Return]    @{listfromloanspage}

Navigating to Loan details page
    Search Request No
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    3
    Click Element    //*[@id="trxdetails_link::1"]

Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot B
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    #Navigating to loan deatils tab
    Navigating to Loan details page
    Runkeyword if    '${ListLength}'!='0'    list from Actual Customer
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromloanspage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    #Verification of Fields not displayed
    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField

Navigating to Funds Tab
    Search Request No
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    3
    Click Element    //*[@id="trxdetails_link::1"]
    Sleep    3
    Wait Until Element Is Visible    //*[@id="tab_Funding::0"]
    Click Element    //*[@id="tab_Funding::0"]

Navigating to Security Analysis Tab
    Search Request No
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    3
    Click Element    //*[@id="trxdetails_link::1"]
    Sleep    2
    Wait Until Element Is Visible    //*[@id="tab_Collateral Analysis::0"]    3
    Click Element    //*[@id="tab_Collateral Analysis::0"]

Clicking in Snapshot page and comparing values with Analysis Tab
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    Navigate to Analysis Tab
    Runkeyword if    '${ListLength}'!='0'    ListfromAnalysisTab
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromcustomerpage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    #Verification of Fields not displayed
    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField

Navigate to Analysis Tab
    Search Request No
    sleep    2
    Wait Until Element Is Visible    //*[@id="tab_Analysis::0"]    2
    Click Element    //*[@id="tab_Analysis::0"]

ListfromAnalysisTab
    sleep    3
    @{listfromAnalysis}    Create List
    Select Finance Center Frame
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]    10
    \    ${var}    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]
    \    Append To List    ${listfromAnalysis}    ${var}
    Set Suite Variable    ${listfromAnalysis}
    Comment    log list    ${listfromcustomerpage}
    [Return]    @{listfromAnalysis}

NavigatingToExposurePage

Clicking in Snapshot page and comparing values_Exposure page
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    Navigate to Exposure tab
    Runkeyword if    '${ListLength}'!='0'    ListfromAnalysisTab
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromcustomerpage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    #Verification of Fields not displayed
    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField
