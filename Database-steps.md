`yourfile.feature`

```gherkin
Feature: Your feature name

  Scenario: Your scenario description
    And I want to execute sql script <YOUR SQL SCRIPT>
    And the table <YOUR TABLE NAME> has the following data:
      | <COLUMN NAME 1>  | <COLUMN NAME 2> | <COLUMN NAME N> |
      | <COLUMN VALUE 1> | <COLUMN VALUE 2>| <COLUMN VALUE N>|
      | <COLUMN VALUE 1> | <COLUMN VALUE 2>| <COLUMN VALUE N>|
    Then the table <YOUR TABLE NAME> should have the following data:
      | <COLUMN NAME 1>  | <COLUMN NAME 2> | <COLUMN NAME N> |
      | <COLUMN VALUE 1> | <COLUMN VALUE 2>| <COLUMN VALUE N>|
```

| Parameter         | Description                                                | Example |
| :---------------- | :--------------------------------------------------------- | :------ |
| `YOUR SQL SCRIPT` | Script file name containing your sql script to run in step | --      |
| `YOUR TABLE NAME` | Table name you want to populate or assert data             | --      |
| `COLUMN NAME`     | Column name of your table                                  | --      |
| `COLUMN VALUE`    | Column value of your table                                 | --      |

##### Examples

- ###### YOUR FEATURE TOGGLE NAME

  Lets assume your application uses a FF4j feature with `retry-on-failure` defined key, and you want enable this feature before run some steps:

  ```gherkin
  Given the feature RETRY_ON_FAILURE is ENABLE
  ```

  You have to define in your test application.yml the features you want to enable and disable using gherkin, the parameter `RETRY_ON_FAILURE` should be present followed by the key of your feature toggle configured in your FF4j

  ```yaml
  features:
    RETRY_ON_FAILURE: retry-on-failure
  ```
