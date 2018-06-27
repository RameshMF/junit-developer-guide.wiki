## Basic Annotations
* [@Test](https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/Test.java)
* [@Before](https://github.com/junit-team/junit4/blob/master/src/main/java/org/junit/Before.java)
* [@After](https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/After.java)
* [@AfterClass](https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/AfterClass.java)
* [@BeforeClass](https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/BeforeClass.java)
* [@Ignore](https://github.com/junit-team/junit4/blob/master/src/main/java/org/junit/Ignore.java)
* [@Runwith](https://github.com/junit-team/junit4/blob/master/src/main/java/org/junit/runner/RunWith.java)

## Parameterized Tests
For Parameterized tests use [https://github.com/junit-team/junit/wiki/Parameterized-tests](@Parameter) and _@RunWith(Parameterized.class)_.

<div class="post-layout">
            <div class="votecell post-layout--left">
                

<div class="vote">
        <input type="hidden" name="_id_" value="24878016">
        <a class="vote-up-off" title="This answer is useful">up vote</a>
        <span itemprop="upvoteCount" class="vote-count-post ">52</span>
        <a class="vote-down-off" title="This answer is not useful">down vote</a>




</div>

            </div>
            


<div class="answercell post-layout--right">
    <div class="post-text" itemprop="text">
<p>This Github search (<code>@interface</code>) gives you the list of all the annotations :</p>

<p><a href="https://github.com/junit-team/junit/search?q=%22%40interface%22&amp;type=Code">https://github.com/junit-team/junit/search?q=%22%40interface%22&amp;type=Code</a></p>

<h3>Basic Annotations</h3>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/Test.java"><code>@Test</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/Before.java"><code>@Before</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/After.java"><code>@After</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/AfterClass.java"><code>@AfterClass</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/BeforeClass.java"><code>@BeforeClass</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/Ignore.java"><code>@Ignore</code></a>
<a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/runner/RunWith.java"><code>@Runwith</code></a></p>

<h3>Parameterized Tests</h3>

<p>For Parameterized tests use <code>@Parameters</code> and <code>@RunWith(Parameterized.class)</code><br>
<a href="https://github.com/junit-team/junit/wiki/Parameterized-tests">https://github.com/junit-team/junit/wiki/Parameterized-tests</a></p>

<h3>Category</h3>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/categories/Category.java"><code>@Category</code></a><br>
Grouping tests into categories. e.g. Fast, Slow etc.</p>

<p><a href="https://github.com/junit-team/junit/wiki/Categories">https://github.com/junit-team/junit/wiki/Categories</a></p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/categories/Categories.java#L84"><code>@IncludeCategory</code></a><br>
Runs only the classes and methods that are
annotated with either the category given with the <code>@IncludeCategory</code>
annotation, or a subtype of that category.</p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/categories/Categories.java#L99"><code>@ExcludeCategory</code></a><br>
Inverse of <code>@IncludeCategory</code></p>

<h3>Rules</h3>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/Rule.java"><code>@Rule</code></a><br>
Rules allow very flexible addition or redefinition of the behavior of each test method in a test class. e.g. Creating a Temp Folder rule for creating a temp folder while running tests.</p>

<p><a href="https://github.com/junit-team/junit/wiki/Rules">https://github.com/junit-team/junit/wiki/Rules</a>   </p>

<h3>Theory and related annotations</h3>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/Theory.java"><code>@Theory</code></a><br>
Theories give more flexible and expressive assertions</p>

<p><a href="https://github.com/junit-team/junit/wiki/Theories">https://github.com/junit-team/junit/wiki/Theories</a>     </p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/DataPoint.java"><code>@DataPoint</code></a><br>
Annotating an field or method with <code>@DataPoint</code> will cause the field value
or the value returned by the method to be used as a potential parameter for
theories in that class </p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/DataPoints.java"><code>@DataPoints</code></a></p>

<p>Extension of <code>@Datapoint</code><br>
Annotating an array or iterable-typed field or method with <code>@DataPoints</code>
will cause the values in the array or iterable given to be used as potential
parameters for theories in that class</p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/FromDataPoints.java"><code>@FromDataPoints</code></a></p>

<p>Annotating a parameter of a <code>@Theory</code> method with <code>@FromDataPoints</code> will limit the
datapoints considered as potential values for that parameter to just the
<code>@DataPoints</code> with the given name  </p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/ParametersSuppliedBy.java"><code>@ParametersSuppliedBy</code></a><br>
Annotating a <code>@Theory</code> method parameter with <code>@ParametersSuppliedBy</code> causes it to be supplied with
values from the named <code>ParameterSupplier</code> when run as a theory</p>

<p><a href="https://github.com/junit-team/junit/blob/master/src/main/java/org/junit/experimental/theories/suppliers/TestedOn.java"><code>@TestedOn</code></a>  </p>

<p>The <code>@TestedOn</code> annotation takes an array of values to be used as data points for the annotated 
parameter.</p>

<p>e.g.</p>

<pre class="lang-java prettyprint prettyprinted" style=""><code><span class="lit">@Theory</span><span class="pln">
</span><span class="kwd">public</span><span class="pln"> </span><span class="kwd">void</span><span class="pln"> multiplyIsInverseOfDivideWithInlineDataPoints</span><span class="pun">(</span><span class="pln">
        </span><span class="lit">@TestedOn</span><span class="pun">(</span><span class="pln">ints </span><span class="pun">=</span><span class="pln"> </span><span class="pun">{</span><span class="lit">0</span><span class="pun">,</span><span class="pln"> </span><span class="lit">5</span><span class="pun">,</span><span class="pln"> </span><span class="lit">10</span><span class="pun">})</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> amount</span><span class="pun">,</span><span class="pln">
        </span><span class="lit">@TestedOn</span><span class="pun">(</span><span class="pln">ints </span><span class="pun">=</span><span class="pln"> </span><span class="pun">{</span><span class="lit">0</span><span class="pun">,</span><span class="pln"> </span><span class="lit">1</span><span class="pun">,</span><span class="pln"> </span><span class="lit">2</span><span class="pun">})</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> m
</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln">
    assumeThat</span><span class="pun">(</span><span class="pln">m</span><span class="pun">,</span><span class="pln"> not</span><span class="pun">(</span><span class="lit">0</span><span class="pun">));</span><span class="pln">
    assertThat</span><span class="pun">(</span><span class="kwd">new</span><span class="pln"> </span><span class="typ">Dollar</span><span class="pun">(</span><span class="pln">amount</span><span class="pun">).</span><span class="pln">times</span><span class="pun">(</span><span class="pln">m</span><span class="pun">).</span><span class="pln">divideBy</span><span class="pun">(</span><span class="pln">m</span><span class="pun">).</span><span class="pln">getAmount</span><span class="pun">(),</span><span class="pln"> is</span><span class="pun">(</span><span class="pln">amount</span><span class="pun">));</span><span class="pln">
</span><span class="pun">}</span></code></pre>
    </div>
    <div class="grid mb0 fw-wrap ai-start jc-end gs8 gsy">
    <div class="grid--cell mr16" style="flex: 1 1 100px;">
<div class="post-menu"><a href="/a/24878016/7430105" title="short permalink to this answer" class="short-link" id="link-post-24878016">share</a><span class="lsep">|</span><a href="/posts/24878016/edit" class="suggest-edit-post" title="revise and improve this post">edit</a><span class="lsep">|</span><a href="#" class="flag-post-link" title="flag this post for serious problems or moderator attention" data-postid="24878016">flag</a></div>                    </div>
    <div class="post-signature grid--cell fl0">
<div class="user-info ">
    <div class="user-action-time">
        <a href="/posts/24878016/revisions" title="show all edits to this post">edited <span title="2015-03-31 05:49:20Z" class="relativetime">Mar 31 '15 at 5:49</span></a>
    </div>
    <div class="user-gravatar32">
        
    </div>
    <div class="user-details">
        
        <div class="-flair">
            
        </div>
    </div>
</div>    </div>
            


