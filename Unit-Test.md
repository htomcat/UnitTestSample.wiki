# Overview
I wanna tell you how to make unit test easily.

# At first
At first, you should know about learning Unit Test.
Unit Test is very convenience tool.
But it has many advantages and disadvantages.
And you have to spend learning a lot of time.
Unit Test is not a silver bullet but you reduce bugs if you learn well.

# What is Unit Test?
You can verify your code work well if you use Unit Test.<br>
Unit Tests help you write better code without bugs and find bugs easily.<br>
You can make modular code which is maintained easily.<br>
To make it, you should write code in test based development mindset.<br>
Routinely writing unit test will make your code more safety, reliable, easier to debug.<br>

# Preparation
if you make a new project or new add cocoa touch framework, Xcode automatically make Unit Test file per target.<br>
<ul>
<li>Before you write test, you need to make testing possible.
Open your project navigation, select <b>Build Setting</b> in your target, then set <b>Defines Module</b> to YES.<br>
If you get the following error, you should set main target's <b>Enable Testability</b> to YES in Build Setting.<br>
<code>
Module was not compiled for testing
</code>
</li>
</ul>

# Usage
## Initial Method
Open a new Unit Test file, then you can see some initial method.
<ul>
<li>setUp</li>
<ul>
<li>This method is called before the invocation of each test method.</li>
</ul>
<li>tearDown</li>
<ul>
<li>This method is called after the invocation of each test method.</li>
</ul>
<li>testExample</li>
<ul>
<li>This method is sample method. So you can modify if you want to change method name or remove etc..</li>
</ul>
<li>testPerformanceExample</li>
<ul>
<li>This method is sample method. So you can modify if you want to change method name or remove etc..</li>
</ul>
</ul>

## Practice
<ul>
<li>
<b>XCTAssertTrue</b> can comfirm condition is true like following code.
</li>
<pre>
<code>
let vc = UIStoryboard(name: "Main", bundle: nil).instantiateInitialViewController()
XCTAssertTrue(vc != nil)
</code>
</pre>
if your test succeed, you can see green light.<br>
In this above case, probably your test could succeed.<br>
Otherwise, if you use <b>XCTAssertFalse</b>, you can see the different test result.<br>
<pre>
<code>
let vc = UIStoryboard(name: "Main", bundle: nil).instantiateInitialViewController()
XCTAssertFalse(vc != nil)
</code>
</pre>
Probabely you can see red light.<br>
It means the test was failed.<br>
<br>
On the other hand, <b>XCTAssertNotNil</b> is also how to check nil.
<pre>
<code>
let vc = UIStoryboard(name: "Main", bundle: nil).instantiateInitialViewController()
XCTAssertNotNil(vc)
</code>
</pre>
</ul>