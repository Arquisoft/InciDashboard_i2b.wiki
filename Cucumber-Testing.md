# Running Cucumber
There are several ways to run scenarios with Cucumber-JVM:

* JUnit Runner
* CLI Runner
* Android Runner
* Third party runners

## JUnit Runner
The JUnit runner uses the JUnit framework to run Cucumber. All you need is a single empty class with an annotation:

``package mypackage;

import cucumber.api.junit.Cucumber;
import org.junit.runner.RunWith;

@RunWith(Cucumber.class)
public class RunCukesTest {
}``