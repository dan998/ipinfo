# ipinfo / IP-Tracer

A legacy Termux/Linux IP-information utility with a PHP menu and command-line options for looking up the device's public IP or querying a supplied IP address.

## Main files

- .IP-Tracer.php — interactive PHP menu.
- ip-tracer — Bash command dispatcher.
- modules/ — lookup, menu, help, and uninstall scripts.
- IP-Tracker.py — an older Python 2-era tracker script.
- install — legacy installer.

## Requirements

- Termux or a compatible Linux environment
- PHP CLI
- Bash
- curl/wget and the utilities used by the selected module

The bundled Python script imports urllib2 and is Python 2 code; it will not run unchanged under current Python 3. The PHP installer also attempts to install the obsolete php5 package, so its setup procedure may fail on current distributions. Review and update the installer before running it.

## Usage

After manually installing a compatible PHP CLI and reviewing the scripts:

~~~bash
bash ip-tracer start
~~~

The command dispatcher also documents options for menu display and IP lookup. Check the script's built-in usage output for the current argument syntax.

## Privacy and responsible use

The scripts send IP addresses to external lookup services, including ip-api.com. IP geolocation is approximate, and the service receives the queried address. Avoid submitting private or sensitive IP information to public services. Only investigate networks and addresses you are authorized to assess.

## Status

This is a legacy project with outdated installation assumptions and a Python 2 component. It needs maintenance and compatibility testing before being recommended for current Termux/Linux systems.
