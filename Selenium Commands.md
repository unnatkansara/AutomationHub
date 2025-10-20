# $${\color{maroon} SELENIUM \space COMMANDS \space [JAVA]}$$


---

## $${\color{blue} Driver}$$
* CREATE CHROME DRIVER
```java
WebDriver driver = new ChromeDriver
```

* QUITTING DRIVER SESSION
```java
driver.quit()
```

* CLOSING CURRENT WINDOW
```java
driver.close()
```

* BROWSER OPTIONS
  * For remote driver Browser options is required, but it is default for what local execution
  * Desired Capabilities was used for selenium 3, selenium 4 uses browser options

  ```browserName```
  * Browser name is set by default when using an Options class instance.
  * ```java
    ChromeOptions chromeOptions = new ChromeOptions();
    String name = chromeOptions.getBrowserName();
    ```

  ```browserVersion```
  * It is used to set browser version at remote end
  * In recent version of selenium if version is not found then selenium manager will automatically download
  * ```java
      ChromeOptions chromeOptions = new ChromeOptions();
      String version = "latest";
      chromeOptions.setBrowserVersion(version);
    ```

  ```pageLoadStrategy```
  * The page load strategy queries the document.readyState as described  below:
  * ```java
      ChromeOptions chromeOptions = new ChromeOptions();
      chromeOptions.setPageLoadStrategy(PageLoadStrategy.NORMAL);
      WebDriver driver = new ChromeDriver(chromeOptions);
    ```
    | Sr | Page Load Strategy | Ready State | Notes |
    | ----------- | ----------- | ----------- | ----------- |
    | 1 | Normal | Complete | Used by default, waits for all resources to download |
    | 2 | Eager | Interactive | DOM access is ready, but other resources like images may still be loading |
    | 3 | None | Any | Does not block WebDriver at all |

  ```platformName```
  * It identifies the operating system at remote end
  * ```java
      ChromeOptions chromeOptions = new ChromeOptions();
  	  String platform = "OS X 10.6";
  	  chromeOptions.setPlatformName(platform);
    ```
    
  ```acceptInsecureCerts```
  * This capability checks whether an expired (or) invalid TLS Certificate is used while navigating during a session.
  * If set to true, invalid certificate will be trusted by the browser.
  * ```java
    ChromeOptions chromeOptions = new ChromeOptions();
    chromeOptions.setAcceptInsecureCerts(true);
    ```
    
  ```timeouts```
  1. ```Script Timeout```
     * Specifies when to interrupt an executing script in a current browsing context.
     * The default timeout 30,000 is imposed when a new session is created by WebDriver.
     * ```java
       ChromeOptions chromeOptions = new ChromeOptions();
      	Duration duration = Duration.of(5, ChronoUnit.SECONDS);
      	chromeOptions.setScriptTimeout(duration);
       ```
  2. ```Page Load Timeout```
     * Specifies the time interval in which web page needs to be loaded in a current browsing context.
     * The default timeout 300,000 is imposed when a new session is created by WebDriver.
     * If page load limits a given/default time frame, the script will be stopped by TimeoutException.
     * ```java
        ChromeOptions chromeOptions = new ChromeOptions();
        Duration duration = Duration.of(5, ChronoUnit.SECONDS);
        chromeOptions.setPageLoadTimeout(duration);
       ```
  
  3. ```Implicit Wait Timeout```
     * This specifies the time to wait for the implicit element location strategy when locating elements.
     * The default timeout 0 is imposed when a new session is created by WebDriver

  ```unhandledPromptBehavior```
* Capability has following states
    1. dismiss
    2. accept
    3. dismiss and notify
    4. accept and notify
    5. ignore
* ```java
   ChromeOptions chromeOptions = new ChromeOptions();
   chromeOptions.setUnhandledPromptBehaviour(UnexpectedAlertBehaviour.DISMISS_AND_NOTIFY);
  ```

```setWindowRect```
* Indicates whether the remote end supports
* ```java
  ChromeOptions chromeOptions = new ChromeOptions();
  chromeOptions.setCapability(CapabilityType.SET_WINDOW_RECT, true);
 ```

  ```strictFileInteractability```
* This new capability indicates if strict interactability checks should be applied to input type=file elements.
* As strict interactability checks are off by default, there is a change in behaviour when using Element Send Keys with hidden file upload controls
* ```java
  ChromeOptions chromeOptions = new ChromeOptions();
  chromeOptions.setCapability(CapabilityType.STRICT_FILE_INTERACTABILITY, true);
```
  ```proxy```
* A proxy server acts as an intermediary for requests between a client and a server.
* In simple terms, the traffic flows through the proxy server on its way to the address you requested and back.
* A proxy server for automation scripts with Selenium could be helpful for:
  * Capture network traffic
  * Mock backend calls made by the website
---

## $${\color{blue} Waits}$$
* IMPLICIT WAIT
  * This is a global setting that applies to every element location call for the entire session.
  * The default value is 0, which means that if the element is not found, it will immediately return an error.
  * If an implicit wait is set, the driver will wait for the duration of the provided value before returning the error. Note that as soon as the element is located, the driver will return the element reference and the code will continue executing
  * so a larger implicit wait value won’t necessarily increase the duration of the session 
  ```java
  driver.manage().timeouts().implicitelyWait(Duration.ofSeconds(2))
  ```

* EXPLICIT WAIT
  * Explicit waits are loops added to the code that poll the application for a specific condition to evaluate as true before it exits the loop and continues to the next command in the code.
  * If the condition is not met before a designated timeout value, the code will give a timeout error.
  * Expected Conditions
    - alertIsPresent
    - attributeContains
    - attributeToBe
    - elementSelectionStateToBe
    - elementToBeClickable
    - elementToBeSelected
    - frameToBeAvailableAndSwitchToIt
    - invisibilityOf
    - invisibilityOfAllElements
    - presenceOfElementLocated
    - urlContains
    - urlMatches
    - titleIs
    - titleContains
    - urlToBe
    - visibilityOf
    - visibilityOfAllElementsLocated
    -  textToBe
    -  ...
      
  ```java
  Wait<WebDriver> wait = new WebDriverWait(driver, Duration.ofSeconds(2));
  wait.until(d -> revealed.isDisplayed());
  ```
* FLUENT WAIT
  * Best way to customize waits is fluent wait 
  ```java
     Wait<WebDriver> wait =
        new FluentWait<>(driver)
            .withTimeout(Duration.ofSeconds(2))
            .pollingEvery(Duration.ofMillis(300))
            .ignoring(ElementNotInteractableException.class);

    wait.until(
        d -> {
          revealed.sendKeys("Displayed");
          return true;
        });
  ```
---
## $${\color{blue} Driver \space Service \space Class}$$
* The Service classes are for managing the starting and stopping of local drivers.
* They cannot be used with a Remote WebDriver session.
* Example to start a driver with a default service instance
* ```java
    ChromeDriverService service = new ChromeDriverService.Builder().build();
    driver = new ChromeDriver(service);
  ```
* Example to set a driver location 
* ```java
    ChromeDriverService service = new ChromeDriverService.Builder().usingDriverExecutable(driverPath).build();
    driver = new ChromeDriver(service);
  ```
* Example to start a driver using specific port
* ```java
    ChromeDriverService service = new ChromeDriverService.Builder().usingPort(1234).build();
    driver = new ChromeDriver(service);
  ```
---
## $${\color{blue} Remote \space WebDriver}$$
* Selenium lets you automate browsers on remote computers if there is a Selenium Grid running on them
* To direct Selenium tests to the remote computer, you need to use a Remote WebDriver class and pass the URL including the port of the grid on that machine.
* Basic Example
* ```java
    ChromeOptions options = new ChromeOptions();
    driver = new RemoteWebDriver(gridUrl, options);
  ```
* Complicated Example to upload file while executing remote scripts 
* ```java
    ChromeOptions options = new ChromeOptions();
    driver = new RemoteWebDriver(gridUrl, options);
    driver.get("https://the-internet.herokuapp.com/upload");
    File uploadFile = new File("src/test/resources/selenium-snapshot.png");

    ((RemoteWebDriver) driver).setFileDetector(new LocalFileDetector());
    WebElement fileInput = driver.findElement(By.cssSelector("input[type=file]"));
    fileInput.sendKeys(uploadFile.getAbsolutePath());
    driver.findElement(By.id("file-submit")).click();
  ```
* Example download a file using remote
  * Chrome, Edge and Firefox each allow you to set the location of the download directory.
  * When you do this on a remote computer, though, the location is on the remote computer’s local file system. Selenium allows you to enable downloads to get these files onto client matchine
  * We must add this flag while starting selenium grid '--enable-managed-downloads true'
  * ```java
      ChromeOptions options = new ChromeOptions();
      options.setEnableDownloads(true);
      driver = new RemoteWebDriver(gridUrl, options);
      // List downloaded files
      List<String> files = ((HasDownloads) driver).getDownloadableFiles();
     // Selenium looks for the name of the provided file in the list and downloads it to the provided target directory
     ((HasDownloads) driver).downloadFile(downloadableFile, targetDirectory)
     // Delete Downloaded Files
     ((HasDownloads) driver).deleteDownloadableFiles();
    ```
* Browser specific functionality usage with remote webdriver Example
  * Each browser has implemented special functionality that is available only to that browser.
  * Each of the Selenium bindings has implemented a different way to use those features in a Remote Session
  * Java requires you to use the Augmenter class, which allows it to automatically pull in implementations for all interfaces that match the capabilities used with the RemoteWebDriver
  * ```java
        // Java requires you to use the Augmenter class, which allows it to automatically pull in implementations for all interfaces that match the capabilities used with          // the RemoteWebDriver
        @Test
        public void augment() {
          ChromeOptions options = new ChromeOptions();
          driver = new RemoteWebDriver(gridUrl, options);
      
          driver = new Augmenter().augment(driver);
      
          Assertions.assertTrue(driver instanceof HasCasting);
        }
        // RemoteWebDriverBuilder automatically augments the driver, so it is a great way to get all the functionality by default
        @Test
        public void remoteWebDriverBuilder() {
          driver =
              RemoteWebDriver.builder()
                  .address(gridUrl)
                  .oneOf(new ChromeOptions())
                  .setCapability("ext:options", Map.of("key", "value"))
                  .config(ClientConfig.defaultConfig())
                  .build();
      
          Assertions.assertTrue(driver instanceof HasCasting);
        }
      }
    ``` 
  

---

## $${\color{blue} Locators}$$

# Traditional list of locators
| Locator | Description |
| ----------- | ----------- |
| CSS selector | Locates elements matching a CSS selector |
| Xpath | Locates elements matching an XPath expression |
| id | Locates elements whose ID attribute matches the search value |
| name | Locates elements whose NAME attribute matches the search value |
| className | Locates elements whose class name contains the search value (compound class names are not permitted) |
| linkText | Locates anchor elements whose visible text matches the search value |
| partialLinkText | Locates anchor elements whose visible text contains the search value. If multiple elements are matching, only the first one will be selected. |

# Utilizing locators
 [1] Using By 
 * Most common method us using By class, it can be importated using statement -> import org.openqa.selenium.By
 * ```java
    import org.openqa.selenium.By;
    WebDriver driver = new ChromeDriver();
    driver.findElement(By.className("information"));
   ```
 [2] Using ByChained
 * The ByChained class enables you to chain two By locators together.
 * For example, instead of having to locate a parent element, and then a child element of that parent, you can instead combine those two FindElement() functions into one
 * ```java
     By example = new ByChained(By.id("login-form"), By.id("username-field"));
     WebElement username_input = driver.findElement(example);
   ```
[3] ByAll
* The ByAll class enables you to utilize two By locators at once, finding elements that mach either of your By locators.
* For example, instead of having to utilize two FindElement() functions to find the username and password input fields seperately, you can instead find them together in one clean FindElements()
* ```java
   By example = new ByAll(By.id("password-field"), By.id("username-field"));
   List<WebElement> login_inputs = driver.findElements(example);
  ```
[4]. Relative Locators
* Selenium 4 introduces Relative Locators (previously called Friendly Locators). These locators are helpful when it is not easy to construct a locator for the desired element, but easy to describe spatially where the element is in relation to an element that does have an easily constructed locator
* ```java
   // ABOVE
   By emailLocator = RelativeLocator.with(By.tagName("input")).above(By.id("password"));

  // BELOW
  By passwordLocator = RelativeLocator.with(By.tagName("input")).below(By.id("email"));

  // LEFT OF
  By cancelLocator = RelativeLocator.with(By.tagName("button")).toLeftOf(By.id("submit"));

  // RIGHT OF
  By submitLocator = RelativeLocator.with(By.tagName("button")).toRightOf(By.id("cancel"));

  // NEAR (When location is not obvious and varies based on page sizes, you can use the near method to identify an element that is at most 50px
  By emailLocator = RelativeLocator.with(By.tagName("input")).near(By.id("lbl-email"));

  // CHAINED RELATIVE LOCATORS
  By submitLocator = RelativeLocator.with(By.tagName("button")).below(By.id("email")).toRightOf(By.id("cancel"));
  ```
## $${\color{blue} Finders}$$
* First matching element
  * Evaluating entire DOM
    - it returns the first reference of the element
    - ```java
         WebElement vegetable = driver.findElement(By.className("tomatoes"));  
      ```
  * Evaluating a subset of the DOM
    - It is useful for narrowing the search of element
    - ```java
        WebElement fruits = driver.findElement(By.id("fruits"));
        WebElement fruit = fruits.findElement(By.className("tomatoes")); 
      ```
  * Evaluating the Shadow DOM
  * Optimized locator
  * All matching elements
  * Get element
* All matching elements
* Find Elements From Element
* Get Active Element

