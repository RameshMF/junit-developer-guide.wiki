<div class="sect3">
<h4 id="running-tests-build-maven"><a class="anchor" href="#running-tests-build-maven"></a>4.2.2. Maven</h4>
<div class="paragraph">
<p>The JUnit team has developed a basic provider for Maven Surefire that lets you run JUnit 4
and JUnit Jupiter tests via <code>mvn test</code>. The <code>pom.xml</code> file in the
<code><a href="https://github.com/junit-team/junit5-samples/tree/r5.2.0/junit5-jupiter-starter-maven">junit5-jupiter-starter-maven</a></code> project demonstrates how to use it and can serve as a starting
point.</p>
</div>
<div class="admonitionblock note">
<table>
<tbody><tr>
<td class="icon">
<i class="fa icon-note" title="Note"></i>
</td>
<td class="content">
Please use Maven Surefire 2.21.0 with the
<code>junit-platform-surefire-provider</code>.
</td>
</tr>
</tbody></table>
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
            <span class="tag">&lt;dependencies&gt;</span>
                <span class="tag">&lt;dependency&gt;</span>
                    <span class="tag">&lt;groupId&gt;</span>org.junit.platform<span class="tag">&lt;/groupId&gt;</span>
                    <span class="tag">&lt;artifactId&gt;</span>junit-platform-surefire-provider<span class="tag">&lt;/artifactId&gt;</span>
                    <span class="tag">&lt;version&gt;</span>1.2.0<span class="tag">&lt;/version&gt;</span>
                <span class="tag">&lt;/dependency&gt;</span>
            <span class="tag">&lt;/dependencies&gt;</span>
        <span class="tag">&lt;/plugin&gt;</span>
    <span class="tag">&lt;/plugins&gt;</span>
<span class="tag">&lt;/build&gt;</span>
...</code></pre>
</div>
</div>
<div class="sect4">
<h5 id="running-tests-build-maven-engines-configure"><a class="anchor" href="#running-tests-build-maven-engines-configure"></a>Configuring Test Engines</h5>
<div class="paragraph">
<p>In order to have Maven Surefire run any tests at all, a <code>TestEngine</code> implementation must
be added to the runtime classpath.</p>
</div>
<div class="paragraph">
<p>To configure support for JUnit Jupiter based tests, configure a <code>test</code> dependency on the
JUnit Jupiter API, and add the JUnit Jupiter <code>TestEngine</code> implementation to the
dependencies of the <code>maven-surefire-plugin</code> similar to the following.</p>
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
            <span class="tag">&lt;dependencies&gt;</span>
                <span class="tag">&lt;dependency&gt;</span>
                    <span class="tag">&lt;groupId&gt;</span>org.junit.platform<span class="tag">&lt;/groupId&gt;</span>
                    <span class="tag">&lt;artifactId&gt;</span>junit-platform-surefire-provider<span class="tag">&lt;/artifactId&gt;</span>
                    <span class="tag">&lt;version&gt;</span>1.2.0<span class="tag">&lt;/version&gt;</span>
                <span class="tag">&lt;/dependency&gt;</span>
                <span class="tag">&lt;dependency&gt;</span>
                    <span class="tag">&lt;groupId&gt;</span>org.junit.jupiter<span class="tag">&lt;/groupId&gt;</span>
                    <span class="tag">&lt;artifactId&gt;</span>junit-jupiter-engine<span class="tag">&lt;/artifactId&gt;</span>
                    <span class="tag">&lt;version&gt;</span>5.2.0<span class="tag">&lt;/version&gt;</span>
                <span class="tag">&lt;/dependency&gt;</span>
            <span class="tag">&lt;/dependencies&gt;</span>
        <span class="tag">&lt;/plugin&gt;</span>
    <span class="tag">&lt;/plugins&gt;</span>
<span class="tag">&lt;/build&gt;</span>
...
<span class="tag">&lt;dependencies&gt;</span>
    ...
    <span class="tag">&lt;dependency&gt;</span>
        <span class="tag">&lt;groupId&gt;</span>org.junit.jupiter<span class="tag">&lt;/groupId&gt;</span>
        <span class="tag">&lt;artifactId&gt;</span>junit-jupiter-api<span class="tag">&lt;/artifactId&gt;</span>
        <span class="tag">&lt;version&gt;</span>5.2.0<span class="tag">&lt;/version&gt;</span>
        <span class="tag">&lt;scope&gt;</span>test<span class="tag">&lt;/scope&gt;</span>
    <span class="tag">&lt;/dependency&gt;</span>
<span class="tag">&lt;/dependencies&gt;</span>
...</code></pre>
</div>
</div>
<div class="paragraph">
<p>The JUnit Platform Surefire Provider can run JUnit 4 based tests as long as you configure
a <code>test</code> dependency on JUnit 4 and add the JUnit Vintage <code>TestEngine</code> implementation to
the dependencies of the <code>maven-surefire-plugin</code> similar to the following.</p>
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
            <span class="tag">&lt;dependencies&gt;</span>
                <span class="tag">&lt;dependency&gt;</span>
                    <span class="tag">&lt;groupId&gt;</span>org.junit.platform<span class="tag">&lt;/groupId&gt;</span>
                    <span class="tag">&lt;artifactId&gt;</span>junit-platform-surefire-provider<span class="tag">&lt;/artifactId&gt;</span>
                    <span class="tag">&lt;version&gt;</span>1.2.0<span class="tag">&lt;/version&gt;</span>
                <span class="tag">&lt;/dependency&gt;</span>
                ...
                <span class="tag">&lt;dependency&gt;</span>
                    <span class="tag">&lt;groupId&gt;</span>org.junit.vintage<span class="tag">&lt;/groupId&gt;</span>
                    <span class="tag">&lt;artifactId&gt;</span>junit-vintage-engine<span class="tag">&lt;/artifactId&gt;</span>
                    <span class="tag">&lt;version&gt;</span>5.2.0<span class="tag">&lt;/version&gt;</span>
                <span class="tag">&lt;/dependency&gt;</span>
            <span class="tag">&lt;/dependencies&gt;</span>
        <span class="tag">&lt;/plugin&gt;</span>
    <span class="tag">&lt;/plugins&gt;</span>
<span class="tag">&lt;/build&gt;</span>
...
<span class="tag">&lt;dependencies&gt;</span>
    ...
    <span class="tag">&lt;dependency&gt;</span>
        <span class="tag">&lt;groupId&gt;</span>junit<span class="tag">&lt;/groupId&gt;</span>
        <span class="tag">&lt;artifactId&gt;</span>junit<span class="tag">&lt;/artifactId&gt;</span>
        <span class="tag">&lt;version&gt;</span>4.12<span class="tag">&lt;/version&gt;</span>
        <span class="tag">&lt;scope&gt;</span>test<span class="tag">&lt;/scope&gt;</span>
    <span class="tag">&lt;/dependency&gt;</span>
<span class="tag">&lt;/dependencies&gt;</span>
...</code></pre>
</div>
</div>
</div>
<div class="sect4">
<h5 id="running-tests-build-maven-test-system-property"><a class="anchor" href="#running-tests-build-maven-test-system-property"></a>Running a Single Test Class</h5>
<div class="paragraph">
<p>The JUnit Platform Surefire Provider supports the <code>test</code> JVM system property supported by
the Maven Surefire Plugin. For example, to run only test methods in the
<code>org.example.MyTest</code> test class you can execute <code>mvn -Dtest=org.example.MyTest test</code> from
the command line. For further details, consult the
<a href="https://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html">Maven Surefire Plugin</a>
documentation.</p>
</div>
</div>
<div class="sect4">
<h5 id="running-tests-build-maven-filter-test-class-names"><a class="anchor" href="#running-tests-build-maven-filter-test-class-names"></a>Filtering by Test Class Names</h5>
<div class="paragraph">
<p>The Maven Surefire Plugin will scan for test classes whose fully qualified names match
the following patterns.</p>
</div>
<div class="ulist">
<ul>
<li>
<p><code>**/Test*.java</code></p>
</li>
<li>
<p><code>**/*Test.java</code></p>
</li>
<li>
<p><code>**/*Tests.java</code></p>
</li>
<li>
<p><code>**/*TestCase.java</code></p>
</li>
</ul>
</div>
<div class="paragraph">
<p>Moreover, it will exclude all nested classes (including static member classes) by default.</p>
</div>
<div class="paragraph">
<p>Note, however, that you can override this default behavior by configuring explicit
<code>include</code> and <code>exclude</code> rules in your <code>pom.xml</code> file. For example, to keep Maven Surefire
from excluding static member classes, you can override its exclude rules.</p>
</div>
<div class="listingblock">
<div class="title">Overriding exclude rules of Maven Surefire</div>
<div class="content">
<pre class="CodeRay highlight"><code data-lang="xml">...
<span class="tag">&lt;build&gt;</span>
    <span class="tag">&lt;plugins&gt;</span>
        ...
        <span class="tag">&lt;plugin&gt;</span>
            <span class="tag">&lt;artifactId&gt;</span>maven-surefire-plugin<span class="tag">&lt;/artifactId&gt;</span>
            <span class="tag">&lt;version&gt;</span>2.21.0<span class="tag">&lt;/version&gt;</span>
            <span class="tag">&lt;configuration&gt;</span>
                <span class="tag">&lt;excludes&gt;</span>
                    <span class="tag">&lt;exclude</span><span class="tag">/&gt;</span>
                <span class="tag">&lt;/excludes&gt;</span>
            <span class="tag">&lt;/configuration&gt;</span>
            ...
        <span class="tag">&lt;/plugin&gt;</span>
    <span class="tag">&lt;/plugins&gt;</span>
<span class="tag">&lt;/build&gt;</span>
...</code></pre>
</div>
</div>
<div class="paragraph">
<p>Please see the
<a href="https://maven.apache.org/surefire/maven-surefire-plugin/examples/inclusion-exclusion.html">Inclusions and Exclusions of Tests</a>
documentation for Maven Surefire for details.</p>
</div>
</div>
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
<div class="sect4">
<h5 id="running-tests-build-maven-config-params"><a class="anchor" href="#running-tests-build-maven-config-params"></a>Configuration Parameters</h5>
<div class="paragraph">
<p>You can set JUnit Platform <a href="#running-tests-config-params">configuration parameters</a> to
influence test discovery and execution by declaring the <code>configurationParameters</code>
property and providing key-value pairs using the Java <code>Properties</code> file syntax (as shown
below) or via the <code>junit-platform.properties</code> file.</p>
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
                    <span class="tag">&lt;configurationParameters&gt;</span>
                        junit.jupiter.conditions.deactivate = *
                        junit.jupiter.extensions.autodetection.enabled = true
                        junit.jupiter.testinstance.lifecycle.default = per_class
                    <span class="tag">&lt;/configurationParameters&gt;</span>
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
</div>