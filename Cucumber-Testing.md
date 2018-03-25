# Running Cucumber
There are several ways to run scenarios with Cucumber-JVM:

* JUnit Runner
* CLI Runner
* Android Runner
* Third party runners

## JUnit Runner
The JUnit runner uses the JUnit framework to run Cucumber. All you need is a single empty class with an annotation:

* @RunWith(Cucumber.class)

And that's what we will use.

We will also need the dependencies for lambda expressions

<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java8</artifactId>
    <version>2.3.1</version>
    <scope>test</scope>
</dependency>

Although we could also use the dependencies for the anotated methods

<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java</artifactId>
    <version>2.3.1</version>
    <scope>test</scope>
</dependency>

The following expression is an example of a cucumber test made with lambda expressions.

package foo;

import cucumber.api.java8.En;
` asdfasdfasdf `

public class MyStepdefs implements En {
    public MyStepdefs() {
        Given("I have (\\d+) cukes in my belly", (Integer cukes) -> {
            System.out.format("Cukes: %n\n", cukes);
        });
    }
}


