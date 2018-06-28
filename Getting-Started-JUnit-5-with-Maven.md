The JUnit team has developed a basic provider for Maven Surefire that lets you run JUnit 4 and JUnit Jupiter tests via `mvn test`. The pom.xml file in the `junit5-jupiter-starter-maven` project demonstrates how to use it and can serve as a starting point.

<div class="sect4">
<h5 id="running-tests-build-maven-filter-tags"><a class="anchor" href="#running-tests-build-maven-filter-tags"></a>Filtering by Tags</h5>
<div class="paragraph">
<p>You can filter tests by tags or <a href="#running-tests-tag-expressions">tag expressions</a> using
the following configuration properties.</p>
</div>
<div class="ulist">
<ul>
<li>
<p>to include <em>tags</em> or <em>tag expressions</em>, use either <code>groups</code> or <code>includeTags</code>.</p>
</li>
<li>
<p>to exclude <em>tags</em> or <em>tag expressions</em>, use either <code>excludedGroups</code> or <code>excludeTags</code>.</p>
</li>
</ul>
</div>
<div class="listingblock">
<div class="content">
<pre class="CodeRay highlight"><code data-lang="xml">...
<span class="tag">&lt;build&gt;</span>
    <span class="tag">&lt;plugins&gt;</span>
        ...
        <span class="tag">&lt;plugin&gt;</span>
            <span class="tag">&lt;artifactId&gt;</span>maven-surefire-plugin<span class="tag">&lt;/artifactId&gt;</span>
            <span class="tag">&lt;version&gt;</span>2.21.0<span class="tag">&lt;/version&gt;</span>
            <span class="tag">&lt;configuration&gt;</span>
                <span class="tag">&lt;properties&gt;</span>
                    <span class="tag">&lt;includeTags&gt;</span>acceptance | !feature-a<span class="tag">&lt;/includeTags&gt;</span>
                    <span class="tag">&lt;excludeTags&gt;</span>integration, regression<span class="tag">&lt;/excludeTags&gt;</span>
                <span class="tag">&lt;/properties&gt;</span>
            <span class="tag">&lt;/configuration&gt;</span>
            <span class="tag">&lt;dependencies&gt;</span>
                ...
            <span class="tag">&lt;/dependencies&gt;</span>
        <span class="tag">&lt;/plugin&gt;</span>
    <span class="tag">&lt;/plugins&gt;</span>
<span class="tag">&lt;/build&gt;</span>
...</code></pre>
</div>
</div>
</div>