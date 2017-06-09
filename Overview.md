<html>

<body>

<b>The SchemeScript plug-in adds a powerful Scheme source code editor to the Eclipse platform.</b>

<h2>Goal</h2>
<p>
	The initial goal of this plug-in was to provide a robust, industrial-strength
	Scheme editor for the Eclipse platform. Eclipse is a state-of-the-art environment
	for Java development and is highly extensible. Unfortunately, at the time this
	project started, there was no good Scheme editor available. So we decided to
	write one. The main inspiration for SchemeScript is, of course, Emacs. But 
	also a few other proprietary Lisp editors the authors worked with.
</p>
<p>
	So the question is: what makes a good Scheme editor? The answer is simple: it
	must make Scheme programming fun, not tedious. Since Scheme source code is exclusively 
	made of S-expressions, it must be optimized for the editing and handling of S-expressions.
	The main ingredients are thus:
</p>
	<ul>
		<li>Parenthesis matching (of course) to highlight the corresponding 
			closing/opening parenthesis;</li>
		<li>Automatic indentation - indentation is what makes Scheme source code readable;</li>
		<li>S-expression-based movements/selection;</li>
		<li>Code completion;</li>
		<li>interaction with an interpreter.</li>
	</ul>
<p> 
	SchemeScript provides all this, and more. Also, almost all features are fully
	configurable, so one can adapt SchemeScript to its particular needs.
</p>

<h2><a name="configuration">Configuration</a></h2>
<p>
	All key sequences described in this document are fully configurable. To change 
	a key configuration:
</p>
<ul>
	<li>open the Preferences page,</li>
	<li>select the Workbench/Keys section,</li>
	<li>select the "Scheme Editing" category in the "Command" section,</li>
	<li>choose the command name,</li>
	<li>add or remove key sequences.</li>
</ul>


<h2><a name="Acknowledgments">Acknowledgments</a></h2>
<p>
	This work has been partly sponsored by:<br/>
	<a href="http://www.nuecho.com"><img src="https://github.com/schemeway/SchemeScript/blob/master/plugin/html/images/nuecho.jpg"/></a>
</p>

<hr/>
</body>
</html>