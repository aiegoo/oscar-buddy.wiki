

<div class="clearboth article-content">
        <p>oscar initial app setup. To implement
it, we chose <a class="reference external" href="http://oscarcommerce.com/">django-oscar</a> because I already know how to deal with Django and
because it seems to be <em>very</em> customizeable.</p>
<p>In <a class="reference external" href="http://django-oscar.readthedocs.org/en/latest/internals/getting_started.html#creating-product-classes-and-fulfillment-partners">the docs</a>
it is mentioned that every shop needs a product class and a fulfillment
partner. The proper way to implement that is to create a data migration.</p>
<p>The docs link to django-south though, the 3rd party database migration library
that has been superceded with Django's own <a class="reference external" href="https://docs.djangoproject.com/en/1.7/topics/migrations/">migration framework</a>. So the
instructions are not 100% clear anymore. After some failed attempts, I worked
out how to properly create data migrations for Oscar.</p>
<div class="section" id="create-a-django-app">
<h2>1. Create a Django app</h2>
<p markdown="1"> > First of all, you need a django app to contain your data migrations. If you
haven't created one yet, do it now: --- </p>
<pre class="literal-block">$ ./manage.py startapp data
</pre>
<p>Then add it to <tt class="docutils literal">INSTALLED_APPS</tt> in your <tt class="docutils literal">settings.py</tt>.</p>
<p>I'd recommend to also create an initial migration, so that your data
migration isn't the first one.</p>
<pre class="literal-block">$ ./manage.py makemigrations --empty data
</pre>
</div>
<div class="section" id="create-a-data-migration">
<h2>2. Create a data migration</h2>
<p>Now you can create an empty data migration. Django's migration framework doesn't
differentiate between data migrations and schema migrations anymore, so you can
just use the <tt class="docutils literal"><span class="pre">--empty</span></tt> argument:</p>
<pre class="literal-block">$ ./manage.py makemigrations --empty data
</pre>
</div>
<div class="section" id="find-dependencies">
<h2>3. Find dependencies</h2>
<p>It is recommended to create initial instances of the following models:</p>
<ul class="simple">
<li>Product Category</li>
<li>Product Class</li>
<li>Fulfillment Partner</li>
<li>Partner Address</li>
</ul>
<p>Additionally, if you don't import countries with <tt class="docutils literal">./manage.py
oscar_populate_countries</tt>, you need to create a <tt class="docutils literal">Country</tt> instance.</p>
<p>In order to create model instances for other apps, you need them as
dependencies. All these models are created in the corresponding initial
migration, therefore you can use the following dependency list:</p>
<div class="highlight"><pre><span></span><span class="n">dependencies</span> <span class="o">=</span> <span class="p">[</span>
    <span class="c1"># Your own app</span>
    <span class="p">(</span><span class="s1">'data'</span><span class="p">,</span> <span class="s1">'0001_initial'</span><span class="p">),</span>
    <span class="c1"># Oscar apps</span>
    <span class="p">(</span><span class="s1">'catalogue'</span><span class="p">,</span> <span class="s1">'0001_initial'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'partner'</span><span class="p">,</span> <span class="s1">'0001_initial'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'address'</span><span class="p">,</span> <span class="s1">'0001_initial'</span><span class="p">),</span>
<span class="p">]</span>
</pre></div>
</div>
<div class="section" id="write-runpython-functions">
<h2>4. Write RunPython functions</h2>
<p>For each of these model types we'll create a function that can be run with the
<tt class="docutils literal">migrations.RunPython</tt> operation. Here's the example for the country:</p>
<div class="highlight"><pre><span></span><span class="k">def</span> <span class="nf">create_countries</span><span class="p">(</span><span class="n">apps</span><span class="p">,</span> <span class="n">schema_editor</span><span class="p">):</span>
    <span class="n">Country</span> <span class="o">=</span> <span class="n">apps</span><span class="o">.</span><span class="n">get_model</span><span class="p">(</span><span class="s2">"address"</span><span class="p">,</span> <span class="s2">"Country"</span><span class="p">)</span>
    <span class="n">Country</span><span class="o">.</span><span class="n">objects</span><span class="o">.</span><span class="n">create</span><span class="p">(</span>
        <span class="n">iso_3166_1_a2</span><span class="o">=</span><span class="s1">'CH'</span><span class="p">,</span>
        <span class="n">iso_3166_1_a3</span><span class="o">=</span><span class="s1">'CHE'</span><span class="p">,</span>
        <span class="n">iso_3166_1_numeric</span><span class="o">=</span><span class="s1">'756'</span><span class="p">,</span>
        <span class="n">printable_name</span><span class="o">=</span><span class="s1">'Schweiz'</span><span class="p">,</span>
        <span class="n">name</span><span class="o">=</span><span class="s1">'Schweiz'</span><span class="p">,</span>
        <span class="n">display_order</span><span class="o">=</span><span class="mi">0</span><span class="p">,</span>
        <span class="n">is_shipping_country</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
</pre></div>
<p>It's important that you use <tt class="docutils literal">address</tt> as app label and not
<tt class="docutils literal">oscar.apps.address</tt> or <tt class="docutils literal">oscar.apps.address.models</tt>.</p>
<p>Add matching functions for all other data types.</p>
</div>
<div class="section" id="example">
<h2>5. Example</h2>
<p>That's it. If you want to see an example of such a data migration, see
<a class="reference external" href="https://178.128.223.232">django-oscar</a>.</p>
</div>
</div>