This page discusses the `WildcardPattern` class.

# Description

The `WilcardPattern` class is modeled after the <a href="http://www.linfo.org/wildcard.html">Linux usage</a> of the term. It includes 3 basic types of wildcard characters:
<ul><li><em>Star Wildcards</em>: a single asterisk is used to indicate 0 or more characters. This is often used for filenames. For example: <code>*.csv</code> is used to identify any filename that ends with ".csv".</li>
<li><em>Question Mark Wildcards</em>: a question mark is used to indicate exactly one character.</li>
<li><em>Square Brackets Wildcard</em>: a series of characters inside a square bracket are used to indicate exactly one character. You can either list the characters consecutively (such as <code>[amz]</code>), or you can use a hyphen to indicate a range (such as <code>[a-j]</code>).</li></ul>

And then (implicitly) any other character in a `WildcardPattern` must be an exact match. For example if you define a pattern `cat.???*`, then the first four characters "cat." must exactly match an incoming String. (And after that there must be 3 or more characters.)

# Code Sample

A simple usage might resemble:

```
File myFile = ...;
WildcardPattern pattern = new WildcardPattern("*.zip");
if (pattern.matches(myFile.getName())) {
  // do something
}
```

# Discussion

Originally I wrote the `WildcardPattern` class as a simpler alternative to the `java.util.regex.Pattern` class.

For example: suppose I want to let users define their own file filter. Many users (or "power users") have a pretty intuitive understanding of use the asterisk as a wildcard. But in my experience it's a much smaller subset of users who want or will benefit from offering a regex-based filter.

And then once I had this in my toolkit: I started using it for myself. There's always going to be a time and place for the complexity of the `Pattern` class, but a lot of the time that's overkill for my needs.