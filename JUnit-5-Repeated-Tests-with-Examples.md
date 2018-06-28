<div class="sect2">
<h3 id="writing-tests-repeated-tests"><a class="anchor" href="#writing-tests-repeated-tests"></a>3.13. Repeated Tests</h3>
<div class="paragraph">
<p>JUnit Jupiter provides the ability to repeat a test a specified number of times simply by
annotating a method with <code>@RepeatedTest</code> and specifying the total number of repetitions
desired. Each invocation of a repeated test behaves like the execution of a regular
<code>@Test</code> method with full support for the same lifecycle callbacks and extensions.</p>
</div>
<div class="paragraph">
<p>The following example demonstrates how to declare a test named <code>repeatedTest()</code> that
will be automatically repeated 10 times.</p>
</div>
<div class="listingblock">
<div class="content">
<pre class="CodeRay highlight"><code data-lang="java"><span class="annotation">@RepeatedTest</span>(<span class="integer">10</span>)
<span class="type">void</span> repeatedTest() {
    <span class="comment">// ...</span>
}</code></pre>
</div>
</div>
<div class="paragraph">
<p>In addition to specifying the number of repetitions, a custom display name can be
configured for each repetition via the <code>name</code> attribute of the <code>@RepeatedTest</code>
annotation. Furthermore, the display name can be a pattern composed of a combination of
static text and dynamic placeholders. The following placeholders are currently supported.</p>
</div>
<div class="ulist">
<ul>
<li>
<p><code>{displayName}</code>: display name of the <code>@RepeatedTest</code> method</p>
</li>
<li>
<p><code>{currentRepetition}</code>: the current repetition count</p>
</li>
<li>
<p><code>{totalRepetitions}</code>: the total number of repetitions</p>
</li>
</ul>
</div>
<div class="paragraph">
<p>The default display name for a given repetition is generated based on the following
pattern: <code>"repetition {currentRepetition} of {totalRepetitions}"</code>. Thus, the display
names for individual repetitions of the previous <code>repeatedTest()</code> example would be:
<code>repetition 1 of 10</code>, <code>repetition 2 of 10</code>, etc. If you would like the display name of
the <code>@RepeatedTest</code> method included in the name of each repetition, you can define your
own custom pattern or use the predefined <code>RepeatedTest.LONG_DISPLAY_NAME</code> pattern. The
latter is equal to <code>"{displayName} :: repetition {currentRepetition} of
{totalRepetitions}"</code> which results in display names for individual repetitions like
<code>repeatedTest() :: repetition 1 of 10</code>, <code>repeatedTest() :: repetition 2 of 10</code>, etc.</p>
</div>
<div class="paragraph">
<p>In order to retrieve information about the current repetition and the total number of
repetitions programmatically, a developer can choose to have an instance of
<code>RepetitionInfo</code> injected into a <code>@RepeatedTest</code>, <code>@BeforeEach</code>, or <code>@AfterEach</code> method.</p>
</div>
<div class="sect3">
<h4 id="writing-tests-repeated-tests-examples"><a class="anchor" href="#writing-tests-repeated-tests-examples"></a>3.13.1. Repeated Test Examples</h4>
<div class="paragraph">
<p>The <code>RepeatedTestsDemo</code> class at the end of this section demonstrates several examples of
repeated tests.</p>
</div>
<div class="paragraph">
<p>The <code>repeatedTest()</code> method is identical to example from the previous section; whereas,
<code>repeatedTestWithRepetitionInfo()</code> demonstrates how to have an instance of
<code>RepetitionInfo</code> injected into a test to access the total number of repetitions for the
current repeated test.</p>
</div>
<div class="paragraph">
<p>The next two methods demonstrate how to include a custom <code>@DisplayName</code> for the
<code>@RepeatedTest</code> method in the display name of each repetition. <code>customDisplayName()</code>
combines a custom display name with a custom pattern and then uses <code>TestInfo</code> to verify
the format of the generated display name. <code>Repeat!</code> is the <code>{displayName}</code> which comes
from the <code>@DisplayName</code> declaration, and <code>1/1</code> comes from
<code>{currentRepetition}/{totalRepetitions}</code>. In contrast,
<code>customDisplayNameWithLongPattern()</code> uses the aforementioned predefined
<code>RepeatedTest.LONG_DISPLAY_NAME</code> pattern.</p>
</div>
<div class="paragraph">
<p><code>repeatedTestInGerman()</code> demonstrates the ability to translate display names of repeated
tests into foreign languages — in this case German, resulting in names for individual
repetitions such as: <code>Wiederholung 1 von 5</code>, <code>Wiederholung 2 von 5</code>, etc.</p>
</div>
<div class="paragraph">
<p>Since the <code>beforeEach()</code> method is annotated with <code>@BeforeEach</code> it will get executed
before each repetition of each repeated test. By having the <code>TestInfo</code> and
<code>RepetitionInfo</code> injected into the method, we see that it’s possible to obtain
information about the currently executing repeated test. Executing <code>RepeatedTestsDemo</code>
with the <code>INFO</code> log level enabled results in the following output.</p>
</div>
<div class="literalblock">
<div class="content">
<pre>INFO: About to execute repetition 1 of 10 for repeatedTest
INFO: About to execute repetition 2 of 10 for repeatedTest
INFO: About to execute repetition 3 of 10 for repeatedTest
INFO: About to execute repetition 4 of 10 for repeatedTest
INFO: About to execute repetition 5 of 10 for repeatedTest
INFO: About to execute repetition 6 of 10 for repeatedTest
INFO: About to execute repetition 7 of 10 for repeatedTest
INFO: About to execute repetition 8 of 10 for repeatedTest
INFO: About to execute repetition 9 of 10 for repeatedTest
INFO: About to execute repetition 10 of 10 for repeatedTest
INFO: About to execute repetition 1 of 5 for repeatedTestWithRepetitionInfo
INFO: About to execute repetition 2 of 5 for repeatedTestWithRepetitionInfo
INFO: About to execute repetition 3 of 5 for repeatedTestWithRepetitionInfo
INFO: About to execute repetition 4 of 5 for repeatedTestWithRepetitionInfo
INFO: About to execute repetition 5 of 5 for repeatedTestWithRepetitionInfo
INFO: About to execute repetition 1 of 1 for customDisplayName
INFO: About to execute repetition 1 of 1 for customDisplayNameWithLongPattern
INFO: About to execute repetition 1 of 5 for repeatedTestInGerman
INFO: About to execute repetition 2 of 5 for repeatedTestInGerman
INFO: About to execute repetition 3 of 5 for repeatedTestInGerman
INFO: About to execute repetition 4 of 5 for repeatedTestInGerman
INFO: About to execute repetition 5 of 5 for repeatedTestInGerman</pre>
</div>
</div>
<div class="listingblock">
<div class="content">
<pre class="CodeRay highlight"><code data-lang="java"><span class="keyword">import</span> <span class="include">static</span> <span class="include">org.junit.jupiter.api.Assertions.assertEquals</span>;

<span class="keyword">import</span> <span class="include">java.util.logging.Logger</span>;

<span class="keyword">import</span> <span class="include">org.junit.jupiter.api.BeforeEach</span>;
<span class="keyword">import</span> <span class="include">org.junit.jupiter.api.DisplayName</span>;
<span class="keyword">import</span> <span class="include">org.junit.jupiter.api.RepeatedTest</span>;
<span class="keyword">import</span> <span class="include">org.junit.jupiter.api.RepetitionInfo</span>;
<span class="keyword">import</span> <span class="include">org.junit.jupiter.api.TestInfo</span>;

<span class="type">class</span> <span class="class">RepeatedTestsDemo</span> {

    <span class="directive">private</span> <span class="predefined-type">Logger</span> logger = <span class="comment">// ...</span>

    <span class="annotation">@BeforeEach</span>
    <span class="type">void</span> beforeEach(TestInfo testInfo, RepetitionInfo repetitionInfo) {
        <span class="type">int</span> currentRepetition = repetitionInfo.getCurrentRepetition();
        <span class="type">int</span> totalRepetitions = repetitionInfo.getTotalRepetitions();
        <span class="predefined-type">String</span> methodName = testInfo.getTestMethod().get().getName();
        logger.info(<span class="predefined-type">String</span>.format(<span class="string"><span class="delimiter">"</span><span class="content">About to execute repetition %d of %d for %s</span><span class="delimiter">"</span></span>, <span class="comment">//</span>
            currentRepetition, totalRepetitions, methodName));
    }

    <span class="annotation">@RepeatedTest</span>(<span class="integer">10</span>)
    <span class="type">void</span> repeatedTest() {
        <span class="comment">// ...</span>
    }

    <span class="annotation">@RepeatedTest</span>(<span class="integer">5</span>)
    <span class="type">void</span> repeatedTestWithRepetitionInfo(RepetitionInfo repetitionInfo) {
        assertEquals(<span class="integer">5</span>, repetitionInfo.getTotalRepetitions());
    }

    <span class="annotation">@RepeatedTest</span>(value = <span class="integer">1</span>, name = <span class="string"><span class="delimiter">"</span><span class="content">{displayName} {currentRepetition}/{totalRepetitions}</span><span class="delimiter">"</span></span>)
    <span class="annotation">@DisplayName</span>(<span class="string"><span class="delimiter">"</span><span class="content">Repeat!</span><span class="delimiter">"</span></span>)
    <span class="type">void</span> customDisplayName(TestInfo testInfo) {
        assertEquals(testInfo.getDisplayName(), <span class="string"><span class="delimiter">"</span><span class="content">Repeat! 1/1</span><span class="delimiter">"</span></span>);
    }

    <span class="annotation">@RepeatedTest</span>(value = <span class="integer">1</span>, name = RepeatedTest.LONG_DISPLAY_NAME)
    <span class="annotation">@DisplayName</span>(<span class="string"><span class="delimiter">"</span><span class="content">Details...</span><span class="delimiter">"</span></span>)
    <span class="type">void</span> customDisplayNameWithLongPattern(TestInfo testInfo) {
        assertEquals(testInfo.getDisplayName(), <span class="string"><span class="delimiter">"</span><span class="content">Details... :: repetition 1 of 1</span><span class="delimiter">"</span></span>);
    }

    <span class="annotation">@RepeatedTest</span>(value = <span class="integer">5</span>, name = <span class="string"><span class="delimiter">"</span><span class="content">Wiederholung {currentRepetition} von {totalRepetitions}</span><span class="delimiter">"</span></span>)
    <span class="type">void</span> repeatedTestInGerman() {
        <span class="comment">// ...</span>
    }

}</code></pre>
</div>
</div>
<div class="paragraph">
<p>When using the <code>ConsoleLauncher</code> or the <code>junitPlatformTest</code> Gradle plugin with the
unicode theme enabled, execution of <code>RepeatedTestsDemo</code> results in the following output
to the console.</p>
</div>
<div class="literalblock">
<div class="content">
<pre>├─ RepeatedTestsDemo ✔
│  ├─ repeatedTest() ✔
│  │  ├─ repetition 1 of 10 ✔
│  │  ├─ repetition 2 of 10 ✔
│  │  ├─ repetition 3 of 10 ✔
│  │  ├─ repetition 4 of 10 ✔
│  │  ├─ repetition 5 of 10 ✔
│  │  ├─ repetition 6 of 10 ✔
│  │  ├─ repetition 7 of 10 ✔
│  │  ├─ repetition 8 of 10 ✔
│  │  ├─ repetition 9 of 10 ✔
│  │  └─ repetition 10 of 10 ✔
│  ├─ repeatedTestWithRepetitionInfo(RepetitionInfo) ✔
│  │  ├─ repetition 1 of 5 ✔
│  │  ├─ repetition 2 of 5 ✔
│  │  ├─ repetition 3 of 5 ✔
│  │  ├─ repetition 4 of 5 ✔
│  │  └─ repetition 5 of 5 ✔
│  ├─ Repeat! ✔
│  │  └─ Repeat! 1/1 ✔
│  ├─ Details... ✔
│  │  └─ Details... :: repetition 1 of 1 ✔
│  └─ repeatedTestInGerman() ✔
│     ├─ Wiederholung 1 von 5 ✔
│     ├─ Wiederholung 2 von 5 ✔
│     ├─ Wiederholung 3 von 5 ✔
│     ├─ Wiederholung 4 von 5 ✔
│     └─ Wiederholung 5 von 5 ✔</pre>
</div>
</div>
</div>
</div>