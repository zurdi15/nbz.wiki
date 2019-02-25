<h1> Welcome to the NBZ wiki! </h1>

The NBZ was launched to provide a framework to automate web browsers to scrap or test any web page, based on [[selenium webdriver|https://github.com/SeleniumHQ/selenium]]. This provides the user a higher level layer and a simpler way to create web testing scripts. Also, [[browsermob-proxy|https://github.com/AutomatedTester/browsermob-proxy-py]] is implemented as proxy into NBZ to capture http requests.

NBZ is configured with small scripts, coded with it self-language named nbz.

**IMPORTANT**: Whenever you want to test into your own browser how a web page behaves to code your script, you must do it into incognito mode. Each script session is executed as if it were incognito mode, a totally new instance of the browser, cache, cookies, local storage and session storage.

== Launching the NBZ ==
* The launcher is the **nbz.sh** file 
* Options:
** **-h**:   Show this help
** **-v**:   Show the current version
** **-s**:   Set the .nbz script
** **-x**:   Enable screen emulation (server) / hide browser screen (desktop)
** **-d**:   Enable debug mode; it is disabled by default

{{{
$> ./nbz.sh -s /path/to/my_script.nbz
$> ./nbz.sh -xs /path/to/my_script.nbz (-x is necesary to run it on server without graphic interface, or hide the browser window if it has graphic interface)
}}}

* Scripts must have .nbz extension.

== Scripting on nbz ==
Scripting on nbz language is huge simple. It is a function based languaje.
You can find the full documentation [[here|https://github.com/zurdi15/NBZ/wiki/1.-NBZ:-Coding-guideline]].