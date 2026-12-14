# Web Scraping With Java

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [What is web scraping with Java?](#what-is-web-scraping-with-java)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is web scraping with Java?

Web scraping with Java means doing in Java what is more often done in Python: requesting public
web pages and turning their HTML into objects your program can work with. It is a natural choice
when the surrounding system is already JVM-based — the scraper then lives in the same build, the
same deployment and the same monitoring as everything else.

Two libraries cover almost all of it. JSoup fetches and parses in a single call and offers both
CSS selectors and XPath, which makes it the right default for pages the server renders complete.
HtmlUnit goes further: it is a headless browser in pure Java, so it executes JavaScript and gives
you the page as it ends up rather than as it arrives. This guide uses each in turn.

## Getting JSoup

The first step of  web scraping with Java is to get the Java libraries. Maven can help here. Use any Java IDE, and create a Maven project. If you do not want to use Maven, head over to this page to find alternate downloads.

In the `pom.xml` (Project Object Model) file, add a new section for dependencies and add a dependency for JSoup. The `pom.xml` file would look something like this:

```java
<dependencies>
    <dependency>
        <groupId>org.jsoup</groupId>
        <artifactId>jsoup</artifactId>
        <version>1.14.1</version>
    </dependency>
</dependencies>
```

With this, we are ready to create a Java scraper.

## Getting and parsing the HTML

The second step of web scraping with Java is to get the HTML from the target URL and parse it into a Java object.  Let’s begin with the imports:

```java
import org.jsoup.Connection;
import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.nodes.Element;
import org.jsoup.select.Elements;
```

Note that it is not a good practice to import everything with a wildcard – `import org.jsoup.*.` Always import exactly what you need. The above imports are what we are going to use in this Java web scraping tutorial.

JSoup provides the `connect` function. This function takes the URL and returns a `Document`. Here is how you can get the page’s HTML:

```java
Document doc = Jsoup.connect("https://en.wikipedia.org/wiki/Jsoup").get();
```

You will often see this line in places, but it has a disadvantage. This shortcut does not have any error handling. A better approach would be to create a function. This function takes a URL as the parameter. First, it creates a connection and stores it in a variable. After that, the `get()` method of the connection object is called to retrieve the HTML document. This document is returned as an instance of the `Document` class. The `get()` method can throw an `IOException`, which needs to be handled.

```java
public static Document getDocument(String url) {
    Connection conn = Jsoup.connect(url);
    Document document = null;
    try {
        document = conn.get();
    } catch (IOException e) {
        e.printStackTrace();
    // handle error
    }
    return document;
}
```

In some instances, you would need to pass a custom user agent. This can be done by sending the user agent string to the `userAgent()` function before calling the `get()` function.

```java
Connection conn = Jsoup.connect(url);
conn.userAgent("custom user agent");
document = conn.get();
```

This action should resolve all the common problems.

## Querying HTML

The most crucial step of any Java web scraper building process is to query the HTML `Document` object for the desired data. This is the point where you will be spending most of your time while writing the web scraper in Java.

JSoup supports many ways to extract the desired elements. There are many methods, such as `getElementByID`, `getElementsByTag`, etc., that make it easier to query the DOM.

Here is an example of navigating to the JSoup page on Wikipedia. Right-click the heading and select Inspect, thus opening the developer tool with the heading selected.

![](https://images.prismic.io/oxylabs-sm/MjdmZDQ4NmEtNWNjOC00ZTJhLWEzNzctYWEzZDdjNmE2MTdh_getelementbyclass-1.png?auto=compress,format&rect=0,0,1301,662&w=1301&h=662&fm=webp&dpr=2&q=50)

In this case, either `getElementByID` or `getElementsByClass` can be used. One important point to note here is that `getElementById` (note the singular `Element`) returns one `Element` object, whereas `getElementsByClass` (note plural `Elements`) returns an Array list of `Element` objects.

Conveniently, this library has a class `Elements` that extends `ArrayList<Element>`. This makes code cleaner and provides more functionality.

In the code example below, the `first()` method can be used to get the first element from the `ArrayList`. After getting the reference of the element, the `text()` method can be called to get the text.

```java
Element firstHeading = document.getElementsByClass("firstHeading").first();
System.out.println(firstHeading.text());
```

These functions are good; however, they are specific to JSoup. For most cases, the select function can be a better choice. The only case when select functions will not work is when you need to traverse up the document. In these cases, you may want to use `parent()`, `children()`, and `child()`. For a complete list of all the available methods, visit this page.

The following code demonstrates how to use the `selectFirst()` method, which returns the first match.

```java
Element firstHeading= document.selectFirst(".firstHeading"); 
```

In this example, `selectFirst()` method was used. If multiple elements need to be selected, you can use the `select()` method. This will take the CSS selector as a parameter and return an instance of Elements, which is an extension of the type `ArrayList<Element>`.

## Getting HtmlUnit

The first step of web scraping with Java is to get the Java libraries. Maven can help here. Create a new maven project or use the one created in the previous section. If you do not want to use Maven, head over to this page to find alternate downloads.

In the `pom.xml` file, add a new section for `dependencies` and add a dependency for HtmlUnit. The `pom.xml` file would look something like this:

```java
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.51.0</version>
</dependency>
```

## Getting the HTML

The second step of web scraping with Java is to retrieve the HTML from the target URL as a Java object.  Let’s begin with the imports:

```java
import com.gargoylesoftware.htmlunit.WebClient;
import com.gargoylesoftware.htmlunit.html.DomNode;
import com.gargoylesoftware.htmlunit.html.DomNodeList;
import com.gargoylesoftware.htmlunit.html.HtmlElement;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
```

As discussed in the previous section, it is not a good practice to do a wildcard import such as `import com.gargoylesoftware.htmlunit.html.*`. Import only what you need. The above imports are what we are going to use in this Java web scraping tutorial.

In this example, we will scrape this Librivox page.

HtmlUnit uses `WebClient` class to get the page. The first step would be to create an instance of this class. In this example, there is no need for CSS rendering, and there is no use of JavaScript as well. We can set the options to disable these two.

```java
WebClient webClient = new WebClient();
webClient.getOptions().setCssEnabled(false);
webClient.getOptions().setJavaScriptEnabled(false);
HtmlPage page = webClient.getPage("https://librivox.org/the-first-men-in-the-moon-by-hg-wells");
```

Note that `getPage()` functions can throw `IOException`. You would need to surround it in try-catch.

Here is one example implementation of a function that returns an instance of `HtmlPage`:

```java
public static HtmlPage getDocument(String url) {
    HtmlPage page = null;
    try (final WebClient webClient = new WebClient()) {
        webClient.getOptions().setCssEnabled(false);
        webClient.getOptions().setJavaScriptEnabled(false);
        page = webClient.getPage(url);
    } catch (IOException e) {
        e.printStackTrace();
    }
    return page;
} 
```

Now we can proceed with the next step.

## Querying HTML with HtmlUnit

There are three categories of methods that can be used with `HTMLPage`. The first is DOM methods such as `getElementById()`, `getElementByName()`, etc. that return one element. These also have their counterparts like `getElementsById()` that return all the matches. These methods return a `DomElement` object or a List of `DomElement` objects.

```java
HtmlPage page = webClient.getPage("https://en.wikipedia.org/wiki/Jsoup");
DomElement firstHeading = page.getElementById("firstHeading");
System.out.print(firstHeading.asNormalizedText()); // prints Jsoup
```

The second category of a selector uses XPath. In this Java web scraping tutorial, we will go through creating a web scraper using Java.

Navigate to this page, right-click the book title and click inspect. If you are already comfortable with XPath, you should be able to see that the XPath to select the book title would be `//div[@class="content-wrap clearfix"]/h1`.

![](https://images.prismic.io/oxylabs-sm/ODFjZjIwOWItMjhhMS00ZjlmLTg1NjctYmM5N2IyMzMxNDUy_selectbyxpath-1.png?auto=compress,format&rect=0,0,1377,575&w=1377&h=575&fm=webp&dpr=2&q=50)

There are two methods that can work with XPath — `getByXPath()` and `getFirstByXPath()`. They return HtmlElement instead of DomElement. Note that special characters like quotation marks will need to be escaped using a backslash:

```java
HtmlElement book = page.getFirstByXPath("//div[@class=\"content-wrap clearfix\"]/h1");
System.out.print(book.asNormalizedText());
```

Lastly, the third category of methods uses CSS selectors. These methods are `querySelector()` and `querySelectorAll()`. They return `DomNode` and `DomNodeList<DomNode>` respectively.

To make this Java web scraper tutorial more realistic, let’s print all the chapter names, reader names, and duration from the page. The first step is to determine the selector that can select all rows. Next, we will use the `querySelectorAll()` method to select all the rows. Finally, we will run a loop on all the rows and call `querySelector()` to extract the content of each cell.

```java
String selector = ".chapter-download tbody tr";
DomNodeList<DomNode> rows = page.querySelectorAll(selector);
for (DomNode row : rows) {
    String chapter = row.querySelector("td:nth-child(2) a").asNormalizedText();
    String reader = row.querySelector("td:nth-child(3) a").asNormalizedText();
    String duration = row.querySelector("td:nth-child(4)").asNormalizedText();
    System.out.println(chapter + "\t " + reader + "\t " + duration);
}
```

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Project setup | A Maven project with the scraping dependency declared in `pom.xml` |
| Fetching with JSoup | A page requested and parsed into a `Document` in one call |
| Querying | Elements selected by CSS selector, by class and by XPath |
| Reading values | Text and attributes extracted from the selected elements |
| Dynamic pages | HtmlUnit used where the content depends on JavaScript |
| Headless browsing | A simulated browser driven from Java, without a visible window |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### JSoup or HtmlUnit?

JSoup for pages whose content is already in the HTML response — it is far faster and simpler. HtmlUnit when the values appear only after scripts run. Fetch the page once with JSoup and look at what comes back; that answers the question in a minute.

### Can I use Selenium from Java instead?

Yes, and it is the better choice when you need a real browser engine rather than HtmlUnit's simulation. See [selenium-proxy-integration-java](https://github.com/oxylabs/selenium-proxy-integration-java) for driving it, proxies included.

### How do I send Java requests through a proxy?

JSoup takes a `Proxy` object on the connection, and HtmlUnit takes the host and port in its `WebClient` constructor, with credentials set on its credentials provider. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) both authenticate with a username and password.

### Does JSoup support XPath?

Yes, alongside CSS selectors — both are shown above. CSS selectors are usually shorter; XPath is more expressive when you need to select on position or on an element's text.

### How do I keep a Java scraper working as the site changes?

Select on stable attributes rather than on generated class names, and fail loudly when a selector returns nothing instead of writing an empty row. Where a target is supported, [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) returns structured fields, which moves that maintenance off your side entirely.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877)
- [Web scraping with Java](https://oxylabs.io/blog/web-scraping-with-java?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) — the full write-up
- [Selenium proxy integration for Java](https://github.com/oxylabs/selenium-proxy-integration-java)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-java&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
