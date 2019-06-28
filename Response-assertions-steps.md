`yourfile.feature`
```gherkin
Feature: Your feature name

  Scenario: Your scenario description
    Then I expect to receive a <HTTP STATUS> status
    Then I expect to receive a <HTTP STATUS> with body <RESPONSE BODY FILE PATH>
    Then I expect <RESPONSE BODY FILE PATH> as response
```
| Parameter            | Description         | Example                     |
| :----------------- | :------------- | :-------------------------------- |
|`REQUEST FILE PATH`|Contents of the file that will be sent in the request for your API|[EXAMPLE](https://github.com/osvaldjr/easy-cucumber#request-file-path)|
|`HTTP METHOD`|Http method to be called against your API|GET\|POST\|PUT\|DELETE|
|`URI`|Your API endpoint|/api/v1/pokemon/1/pikachu|
|`PATH TO REQUEST DEFINITION FILE`|Json file defining url, method, body, headers and query params|[EXAMPLE](https://github.com/osvaldjr/easy-cucumber#path-to-request-definition-file)|
|`HTTP STATUS`|Http status expected to be returned by your API|200|
|`RESPONSE BODY FILE PATH`|Contents of the response body expected to be returned by your API|[EXAMPLE](https://github.com/osvaldjr/easy-cucumber#response-body-file-path)|

##### Examples

- ###### REQUEST FILE PATH
    If you want to define the content in request body to your application, you should use this step to tell where the body content file is located
    ```gherkin
    Given I have a request with body http_request_body
    ```
    Using this step, you should put a file `http_request_body.json` in your `resources/data/pokemon/` folder, witch will contain data you want to be sent to your application
    After that, you can use step above to make request to your application
    ```gherkin
    Given I make a POST to /
    ```
- ###### PATH TO REQUEST DEFINITION FILE
    If you want to define your entire request at one time and execute it, you can use this step
    ```gherkin
    When I make a request defined in http_request_post
    ```
    Using this step, you should put a file `http_request_post.json` in your `resources/data/pokemon/` folder, witch will contain all information necessary to make request to your application. Easy Cucumber will load file contents and execute request.

    ```json
        {
          "url": "/test",
          "method": "POST",
          "body": {
            "name": "Linux"
          },
          "headers": {},
          "queryParams": {}
        }
    ```
- ###### RESPONSE BODY FILE PATH
    With this step you can define the expected response that your API should return

    ```gherkin
    Then I expect http_response_body_expected as response
    ```
    Using this step, you should put a file `http_response_body_expected.json` in your `resources/data/pokemon/` folder. Easy cucumber will load file contents and match against the data your API returned
    