The NBZ was launched to provide a framework to automate web browsers to scrap or test any web page, based on [selenium webdriver](https://github.com/SeleniumHQ/selenium). This provides the user a higher level layer and a simpler way to create web testing scripts. Also, [browsermob-proxy](https://github.com/AutomatedTester/browsermob-proxy-py) is implemented as proxy into NBZ to capture http requests.

NBZ is configured with nbz scripts.

> <b>IMPORTANT</b>: Whenever you want to test into your own browser how a web page behaves to code your script, you must do it into incognito mode. Each script session is executed as if it were incognito mode, a totally new instance of the browser, cache, cookies, local storage and session storage.

<br>
<h2> Launching the NBZ </h2>

- The launcher is the <b>nbz.sh</b> file 

- Options:

    - <b>-h</b>:    Show this help
    - <b>-v</b>:    Show the current version
    - <b>-s</b>:    Set the .nbz script
    - <b>-p</b>:    Set the script parameters (can be used multiple times)
    - <b>-x</b>:    Enable screen emulation (server) / hide browser screen (desktop)
    - <b>-r</b>:    Set custom resolution for screen emulation
    - <b>-P</b>:    Enable proxy
    - <b>-d</b>:    Enable debug mode; it is disabled by default


- Scripts must have <b>.nbz</b> extension.

        $> ./nbz.sh -s /path/to/my_script.nbz

        $> ./nbz.sh -xs /path/to/my_script.nbz (-x is necesary to run it on server without graphic interface, or hide the browser window if it has graphic interface)

- If you want to set some parameters to the script and use them into it, just use the -p option one or more times. Then in the .nbz script, use the get_parameter() function, with the index position of the parameter you want to load:

        $> ./nbz.sh -s /path/to/my_script.nbz -p "My parameter 1" -p "My parameter 2"

        # My awesome nbz script, with script parameters

        p0 = get_parameter(0);
        p1 = get_parameter(1);

        # -> p0 = "My parameter 0"
        # -> p1 = "My parameter 1"

<br>
<h2> Scripting on nbz </h2>


Scripting on nbz language is huge simple. It is a function based languaje.
You can find the full documentation [here](https://github.com/zurdi15/NBZ/wiki/1.-Coding-guideline).