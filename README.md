# Appium Cheat Sheet

## Quick Reference

Appium is an open-source mobile automation framework for testing native, hybrid, and mobile web apps on iOS and Android platforms.

### Setup and Installation

```bash
# Install Appium
npm install -g appium

# Install drivers
appium driver install uiautomator2  # Android
appium driver install xcuitest      # iOS

# Start Appium server
appium

# Start with specific options
appium --port 4723 --relaxed-security --log-level debug

# Install Appium Doctor
npm install -g appium-doctor

# Check setup
appium-doctor --android
appium-doctor --ios
```

## Basic Setup

### Desired Capabilities

```javascript
// Android capabilities
const androidCaps = {
  platformName: 'Android',
  platformVersion: '11.0',
  deviceName: 'Android Emulator',
  app: '/path/to/app.apk',
  appPackage: 'com.example.app',
  appActivity: '.MainActivity',
  automationName: 'UiAutomator2',
  noReset: true,
  autoGrantPermissions: true
};

// iOS capabilities
const iosCaps = {
  platformName: 'iOS',
  platformVersion: '15.0',
  deviceName: 'iPhone 13',
  app: '/path/to/app.app',
  bundleId: 'com.example.app',
  automationName: 'XCUITest',
  noReset: true
};

// Web testing capabilities
const webCaps = {
  platformName: 'Android',
  platformVersion: '11.0',
  deviceName: 'Android Emulator',
  browserName: 'Chrome',
  automationName: 'UiAutomator2'
};
```

### Driver Initialization

```javascript
const { remote } = require('webdriverio');

// Initialize driver
async function initializeDriver() {
  const driver = await remote({
    port: 4723,
    capabilities: androidCaps
  });
  
  return driver;
}

// With try-catch
async function createDriver(capabilities) {
  try {
    const driver = await remote({
      protocol: 'http',
      hostname: '127.0.0.1',
      port: 4723,
      path: '/wd/hub/',
      capabilities,
      logLevel: 'error'
    });
    
    await driver.setTimeout({ implicit: 10000 });
    return driver;
  } catch (error) {
    console.error('Failed to create driver:', error);
    throw error;
  }
}
```

## Element Location

### Finding Elements

```javascript
// By accessibility ID
const element = await driver.$('~accessibility-id');

// By ID (Android resource-id, iOS accessibility identifier)
const elementById = await driver.$('#element-id');

// By class name
const elementByClass = await driver.$('.android.widget.TextView');

// By XPath
const elementByXPath = await driver.$('//android.widget.Button[@text="Click me"]');

// By Android UIAutomator selector
const elementByUiAutomator = await driver.$('android=new UiSelector().text("Submit")');

// By iOS predicate
const elementByPredicate = await driver.$('ios=label == "Submit"');

// By iOS class chain
const elementByClassChain = await driver.$('ios=**/XCUIElementTypeButton[`label == "Submit"`]');

// Find multiple elements
const elements = await driver.$$('android.widget.TextView');

// Find element within another element
const parentElement = await driver.$('#parent-id');
const childElement = await parentElement.$('.child-class');
```

### Advanced Element Selection

```javascript
// Wait for element to be present
const element = await driver.waitUntil(async () => {
  const el = await driver.$('#element-id');
  return el.isExisting();
}, {
  timeout: 10000,
  timeoutMsg: 'Element not found after 10 seconds'
});

// Custom wait conditions
await driver.waitUntil(async () => {
  const element = await driver.$('#loading');
  return !(await element.isDisplayed());
}, {
  timeout: 30000,
  timeoutMsg: 'Loading did not disappear'
});

// Find element by text content
const findByText = async (text) => {
  const isAndroid = await driver.isAndroid;
  
  if (isAndroid) {
    return await driver.$(`android=new UiSelector().textContains("${text}")`);
  } else {
    return await driver.$(`ios=label CONTAINS "${text}"`);
  }
};
```

## Interactions

### Basic Actions

```javascript
// Tap/Click
await element.click();

// Send text
await element.setValue('Hello World');
await element.addValue(' Additional text');

// Clear text
await element.clearValue();

// Get text
const text = await element.getText();

// Get attribute
const isEnabled = await element.getAttribute('enabled');
const text = await element.getAttribute('text');

// Check element state
const isDisplayed = await element.isDisplayed();
const isEnabled = await element.isEnabled();
const isSelected = await element.isSelected();

// Get element properties
const location = await element.getLocation();
const size = await element.getSize();
const rect = await element.getRect();
```

### Advanced Gestures

```javascript
// Swipe actions
await driver.swipe(100, 500, 100, 100, 1000); // startX, startY, endX, endY, duration

// Scroll
await driver.scroll(element, anotherElement);

// Touch actions using W3C actions
await driver.performActions([{
  type: 'pointer',
  id: 'finger1',
  parameters: { pointerType: 'touch' },
  actions: [
    { type: 'pointerMove', duration: 0, x: 100, y: 100 },
    { type: 'pointerDown', button: 0 },
    { type: 'pause', duration: 100 },
    { type: 'pointerMove', duration: 1000, x: 100, y: 500 },
    { type: 'pointerUp', button: 0 }
  ]
}]);

// Pinch/Zoom gestures
await driver.pinchOpen(element, 50, 50, 1000);
await driver.pinchClose(element, 50, 50, 1000);

// Long press
await driver.touchAction([
  { action: 'press', x: 100, y: 200 },
  { action: 'wait', ms: 2000 },
  { action: 'release' }
]);

// Multi-touch
await driver.multiTouchAction([
  [
    { action: 'press', x: 100, y: 100 },
    { action: 'moveTo', x: 50, y: 50 },
    { action: 'release' }
  ],
  [
    { action: 'press', x: 200, y: 200 },
    { action: 'moveTo', x: 250, y: 250 },
    { action: 'release' }
  ]
]);
```

## App Management

### App Lifecycle

```javascript
// Install app
await driver.installApp('/path/to/app.apk');

// Launch app
await driver.launchApp();

// Close app
await driver.closeApp();

// Remove app
await driver.removeApp('com.example.app');

// Check if app is installed
const isInstalled = await driver.isAppInstalled('com.example.app');

// Terminate app
await driver.terminateApp('com.example.app');

// Activate app
await driver.activateApp('com.example.app');

// Get app state
const appState = await driver.queryAppState('com.example.app');
// States: 0 = not installed, 1 = not running, 2 = running in background, 3 = running in background (suspended), 4 = running in foreground

// Reset app
await driver.reset();
```

### Device Control

```javascript
// Device orientation
await driver.setOrientation('LANDSCAPE');
const orientation = await driver.getOrientation();

// Lock/unlock device
await driver.lock(5); // Lock for 5 seconds
await driver.unlock();

// Background app
await driver.background(5); // Background for 5 seconds

// Shake device
await driver.shake();

// Take screenshot
const screenshot = await driver.takeScreenshot();

// Get device time
const time = await driver.getDeviceTime();

// Open notifications (Android)
await driver.openNotifications();

// Key events
await driver.pressKeyCode(4); // Android back button
await driver.longPressKeyCode(4);

// Home button
await driver.pressKeyCode(3); // Android home button
```

## Platform-Specific Features

### Android Specific

```javascript
// Start activity
await driver.startActivity({
  appPackage: 'com.example.app',
  appActivity: '.MainActivity'
});

// Get current activity
const activity = await driver.getCurrentActivity();

// Get current package
const packageName = await driver.getCurrentPackage();

// Network connection
await driver.setNetworkConnection(1); // Airplane mode
const networkConnection = await driver.getNetworkConnection();

// SMS simulation
await driver.sendSMS('123456789', 'Test message');

// GSM call simulation
await driver.gsmCall('123456789', 'call');

// Fingerprint authentication (emulator)
await driver.fingerprint(1); // Simulate fingerprint with ID 1

// Toggle airplane mode
await driver.toggleAirplaneMode();

// Toggle data
await driver.toggleData();

// Toggle WiFi
await driver.toggleWiFi();

// Toggle location services
await driver.toggleLocationServices();

// Push file to device
await driver.pushFile('/data/local/tmp/test.txt', 'VGVzdCBjb250ZW50'); // Base64 encoded

// Pull file from device
const fileContent = await driver.pullFile('/data/local/tmp/test.txt');
```

### iOS Specific

```javascript
// Shake device
await driver.shake();

// Touch ID / Face ID simulation
await driver.touchId(true); // true for successful auth, false for failure

// Siri commands
await driver.execute('mobile: siri', { text: 'What time is it?' });

// Deep link
await driver.execute('mobile: deepLink', { url: 'myapp://home', package: 'com.example.app' });

// Pasteboard
await driver.execute('mobile: setPasteboard', { content: 'Hello World' });
const pasteboardContent = await driver.execute('mobile: getPasteboard');

// Battery info
const batteryInfo = await driver.execute('mobile: batteryInfo');

// Device info
const deviceInfo = await driver.execute('mobile: deviceInfo');

// Alert handling
await driver.acceptAlert();
await driver.dismissAlert();
const alertText = await driver.getAlertText();
await driver.setAlertText('Response text');
```

## Test Patterns

### Page Object Model

```javascript
// BasePage.js
class BasePage {
  constructor(driver) {
    this.driver = driver;
  }

  async waitForElement(selector, timeout = 10000) {
    return await this.driver.waitUntil(async () => {
      const element = await this.driver.$(selector);
      return element.isExisting();
    }, { timeout, timeoutMsg: `Element ${selector} not found` });
  }

  async tapElement(selector) {
    await this.waitForElement(selector);
    const element = await this.driver.$(selector);
    await element.click();
  }

  async enterText(selector, text) {
    await this.waitForElement(selector);
    const element = await this.driver.$(selector);
    await element.setValue(text);
  }
}

// LoginPage.js
class LoginPage extends BasePage {
  constructor(driver) {
    super(driver);
    this.selectors = {
      usernameField: '#username',
      passwordField: '#password',
      loginButton: '#login-btn',
      errorMessage: '.error-message'
    };
  }

  async login(username, password) {
    await this.enterText(this.selectors.usernameField, username);
    await this.enterText(this.selectors.passwordField, password);
    await this.tapElement(this.selectors.loginButton);
  }

  async getErrorMessage() {
    const element = await this.driver.$(this.selectors.errorMessage);
    return await element.getText();
  }

  async isLoginButtonEnabled() {
    const element = await this.driver.$(this.selectors.loginButton);
    return await element.isEnabled();
  }
}

// Test usage
const loginPage = new LoginPage(driver);
await loginPage.login('testuser', 'password123');
```

### Test Data Management

```javascript
// testData.js
const testData = {
  users: {
    valid: {
      username: 'testuser@example.com',
      password: 'SecurePassword123'
    },
    invalid: {
      username: 'invalid@example.com',
      password: 'wrongpassword'
    }
  },
  products: [
    { name: 'Product 1', price: '$19.99' },
    { name: 'Product 2', price: '$29.99' }
  ]
};

// DataProvider.js
class DataProvider {
  static getValidUser() {
    return testData.users.valid;
  }

  static getInvalidUser() {
    return testData.users.invalid;
  }

  static getRandomProduct() {
    const products = testData.products;
    return products[Math.floor(Math.random() * products.length)];
  }
}

// Test usage
const user = DataProvider.getValidUser();
await loginPage.login(user.username, user.password);
```

### Helper Functions

```javascript
// helpers.js
class TestHelpers {
  static async waitForLoadingToDisappear(driver, timeout = 30000) {
    await driver.waitUntil(async () => {
      const loadingElements = await driver.$$('.loading, .spinner, [data-testid="loading"]');
      return loadingElements.length === 0;
    }, { timeout, timeoutMsg: 'Loading indicator did not disappear' });
  }

  static async scrollToElement(driver, element) {
    const isAndroid = driver.isAndroid;
    
    if (isAndroid) {
      await driver.execute('mobile: scrollGesture', {
        elementId: element.elementId,
        direction: 'down',
        percent: 0.75
      });
    } else {
      await driver.execute('mobile: scroll', { element, direction: 'down' });
    }
  }

  static async takeScreenshotOnFailure(driver, testName) {
    try {
      const screenshot = await driver.takeScreenshot();
      const fs = require('fs');
      const path = `./screenshots/${testName}-${Date.now()}.png`;
      fs.writeFileSync(path, screenshot, 'base64');
      console.log(`Screenshot saved: ${path}`);
    } catch (error) {
      console.error('Failed to take screenshot:', error);
    }
  }

  static async retryAction(action, maxRetries = 3, delay = 1000) {
    for (let i = 0; i < maxRetries; i++) {
      try {
        return await action();
      } catch (error) {
        if (i === maxRetries - 1) throw error;
        await new Promise(resolve => setTimeout(resolve, delay));
      }
    }
  }
}
```

## Testing Frameworks Integration

### Mocha Integration

```javascript
// test.spec.js
const { remote } = require('webdriverio');
const { describe, it, before, after } = require('mocha');
const { expect } = require('chai');

describe('Mobile App Tests', () => {
  let driver;

  before(async () => {
    driver = await remote({
      port: 4723,
      capabilities: {
        platformName: 'Android',
        deviceName: 'Android Emulator',
        app: '/path/to/app.apk',
        automationName: 'UiAutomator2'
      }
    });
    await driver.setTimeout({ implicit: 10000 });
  });

  after(async () => {
    if (driver) {
      await driver.deleteSession();
    }
  });

  it('should login with valid credentials', async () => {
    const usernameField = await driver.$('#username');
    const passwordField = await driver.$('#password');
    const loginButton = await driver.$('#login-btn');

    await usernameField.setValue('testuser@example.com');
    await passwordField.setValue('password123');
    await loginButton.click();

    const welcomeMessage = await driver.$('#welcome-message');
    const isDisplayed = await welcomeMessage.isDisplayed();
    expect(isDisplayed).to.be.true;
  });

  it('should display error for invalid credentials', async () => {
    const usernameField = await driver.$('#username');
    const passwordField = await driver.$('#password');
    const loginButton = await driver.$('#login-btn');

    await usernameField.setValue('invalid@example.com');
    await passwordField.setValue('wrongpassword');
    await loginButton.click();

    const errorMessage = await driver.$('.error-message');
    const errorText = await errorMessage.getText();
    expect(errorText).to.include('Invalid credentials');
  });
});
```

### Jest Integration

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'node',
  testTimeout: 60000,
  setupFilesAfterEnv: ['<rootDir>/test/setup.js']
};

// setup.js
const { remote } = require('webdriverio');

global.driver = null;

beforeAll(async () => {
  global.driver = await remote({
    port: 4723,
    capabilities: {
      platformName: 'Android',
      deviceName: 'Android Emulator',
      app: process.env.APP_PATH,
      automationName: 'UiAutomator2'
    }
  });
});

afterAll(async () => {
  if (global.driver) {
    await global.driver.deleteSession();
  }
});

// test.test.js
describe('App Tests', () => {
  test('should navigate to home screen', async () => {
    const homeButton = await driver.$('#home-btn');
    await homeButton.click();

    const homeTitle = await driver.$('#home-title');
    const titleText = await homeTitle.getText();
    
    expect(titleText).toBe('Welcome Home');
  });
});
```

## Debugging and Troubleshooting

### Debugging Techniques

```javascript
// Enable debug logging
const driver = await remote({
  port: 4723,
  capabilities: capabilities,
  logLevel: 'debug'
});

// Take screenshots for debugging
async function debugScreenshot(driver, filename) {
  const screenshot = await driver.takeScreenshot();
  require('fs').writeFileSync(`debug-${filename}.png`, screenshot, 'base64');
}

// Log page source for debugging
async function debugPageSource(driver) {
  const source = await driver.getPageSource();
  console.log('Page Source:', source);
}

// Wait with retry and logging
async function waitForElementWithDebug(driver, selector, timeout = 10000) {
  console.log(`Waiting for element: ${selector}`);
  
  try {
    await driver.waitUntil(async () => {
      const element = await driver.$(selector);
      const exists = await element.isExisting();
      console.log(`Element ${selector} exists: ${exists}`);
      return exists;
    }, { timeout });
  } catch (error) {
    console.error(`Element ${selector} not found after ${timeout}ms`);
    await debugScreenshot(driver, `failed-${selector.replace(/[^a-zA-Z0-9]/g, '')}`);
    throw error;
  }
}

// Element inspection helper
async function inspectElement(driver, selector) {
  const element = await driver.$(selector);
  
  console.log('Element inspection:', {
    exists: await element.isExisting(),
    displayed: await element.isDisplayed(),
    enabled: await element.isEnabled(),
    text: await element.getText().catch(() => 'N/A'),
    location: await element.getLocation().catch(() => 'N/A'),
    size: await element.getSize().catch(() => 'N/A')
  });
}
```

### Performance Monitoring

```javascript
// Measure app launch time
async function measureAppLaunchTime(driver) {
  const startTime = Date.now();
  
  await driver.launchApp();
  
  // Wait for app to be fully loaded
  await driver.waitUntil(async () => {
    const element = await driver.$('#main-content');
    return element.isDisplayed();
  }, { timeout: 30000 });
  
  const endTime = Date.now();
  const launchTime = endTime - startTime;
  
  console.log(`App launch time: ${launchTime}ms`);
  return launchTime;
}

// Memory usage monitoring (Android)
async function getMemoryUsage(driver, packageName) {
  const memInfo = await driver.execute('mobile: shell', {
    command: `dumpsys meminfo ${packageName} | grep "TOTAL PSS"`
  });
  
  console.log('Memory usage:', memInfo);
  return memInfo;
}
```

## CI/CD Integration

### GitHub Actions

```yaml
name: Mobile Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  android-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'
        
    - name: Install dependencies
      run: npm install
      
    - name: Setup Android SDK
      uses: android-actions/setup-android@v2
      
    - name: Start Android Emulator
      uses: reactivecircus/android-emulator-runner@v2
      with:
        api-level: 29
        target: default
        arch: x86_64
        script: |
          npm install -g appium
          appium driver install uiautomator2
          appium &
          sleep 10
          npm test
          
    - name: Upload test results
      uses: actions/upload-artifact@v2
      if: always()
      with:
        name: test-results
        path: test-results/
```

## Official Resources

- [Appium Documentation](http://appium.io/docs/en/about-appium/intro/)
- [Appium GitHub](https://github.com/appium/appium)
- [WebDriverIO Documentation](https://webdriver.io/docs/gettingstarted)
- [Appium Inspector](https://github.com/appium/appium-inspector)
- [Mobile Testing Best Practices](http://appium.io/docs/en/about-appium/philosophy/)

## Community and Tools

- [Appium Discuss](https://discuss.appium.io/)
- [Stack Overflow - Appium](https://stackoverflow.com/questions/tagged/appium)
- [Awesome Appium](https://github.com/SrinivasanTarget/awesome-appium)
- [Appium Desktop](https://github.com/appium/appium-desktop)
- [Appium Boilerplate](https://github.com/webdriverio/appium-boilerplate)