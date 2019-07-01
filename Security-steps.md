`yourfile.feature`
```gherkin
Feature: Your feature name

  Scenario: Your scenario description
    Given import context from open API specification "<PATH OPEN API>"
    Given verify that the proxy has captured host information
    Given exclude urls from scan
      | url             |
      | http://.*/api.* |
      | http://.*/v2.*  |
      | http://.*/error |
    Given generate the session proxy
    Given generate ACTIVE security test HTML report
    Given remove all alerts
    Given wait passive scan running
    When remove alerts
      | url             |
      | http://.*/api.* |
      | http://.*/v2.*  |
      | http://.*/error |
    When recovery list of alerts
    When import scan policy "<POLICY NAME>"
    When run active scan
    Then the number of risks per category should not be greater than  
      | low | medium | high | informational |
      | 1   | 0      | 0    | 0             |
```
| Parameter            | Description         | 
| :----------------- | :------------- | 
|`PATH OPEN API`|URI Open API, consider in path the target url _${target.url}/v2/api-docs_. Example: **"/v2/api-docs"** |200|
|`POLICY NAME`|Name of the policy to be imported. This policy should be in the folder _src/test/resources/policy/defaut.policy_. Example: **"defaut.policy"**.<br>Generate policy steps:<br>1. Open ZAP;<br>2. Select **Analyse** menu option and select **Scan Policy Manager**;<br>3. Create your policy, select and export file;|

# Known issues
- **Step "remove alerts" do not update data report**<br>
Because ZAP runs in daemon mode, removing existing alerts does not update the report.