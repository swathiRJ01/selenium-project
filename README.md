# selenium-project
automated testing
 <html>
        <head>
            <title>Test Report</title>
            <style>
                body { font-family: Arial; padding: 20px; }
                .pass { color: green; }
                .fail { color: red; }
                .error { color: orange; }
            </style>
        </head>
        <body>
            <h1>Selenium Test Report</h1>
            <h3>Total Tests: 1</h3>
            <p class='pass'>Passed: 0</p>
            <p class='fail'>Failed: 0</p>
            <p class='error'>Errors: 1</p>
            <hr>
            <h2>Details:</h2>
        <h3>Errors:</h3><p class='error'><b>test_login_add_to_cart_logout (__main__.SauceDemoTests.test_login_add_to_cart_logout)</b><br>Traceback (most recent call last):
  File "C:\Users\User\OneDrive\Desktop\sel\form_automation.py", line 46, in test_login_add_to_cart_logout
    products_title = self.wait.until(
                     ^^^^^^^^^^^^^^^^
  File "C:\Users\User\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\LocalCache\local-packages\Python311\site-packages\selenium\webdriver\support\wait.py", line 138, in until
    raise TimeoutException(message, screen, stacktrace)
selenium.common.exceptions.TimeoutException: Message: 
Stacktrace:
Symbols not available. Dumping unresolved backtrace:
	0x7a4093
	0x7a40d4
	0x5ae71d
	0x5fa03d
	0x5fa41b
	0x6417f2
	0x61c954
	0x63ee17
	0x61c706
	0x5eda30
	0x5eed54
	0xa15744
	0xa1091a
	0x7cc322
	0x7bc458
	0x7c31dd
	0x7ac408
	0x7ac5cc
	0x79675a
	0x75105d49
	0x7761d6db
	0x7761d661

</p></body></html>
