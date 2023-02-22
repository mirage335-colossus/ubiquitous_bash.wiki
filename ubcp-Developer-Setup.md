# Portable Script

Begin with ' package_ubiquitous_bash-msw-rotten.7z ' . Edit and compile, or use the lean, compressed, or similar scripts. Configure and refresh anchor scripts to run script functions from same program (combined batch and bash script with appropriate comment characters) from either Cygwin/MSW or GNU/Unix.

An anchor script with 'ubcp' included under the '_local/ubcp' directory will ignore an installation at '`C:\core\infrastructure\ubcp`' . Otherwise, the installation an installation at '`C:\core\infrastructure\ubcp`' . This allows just the bare scripts - usually a few megabytes at most - to ship without the heavier 'ubcp' included, while also not incurring version compatibility issues for truly portable usage.




# Setup

## Automatic (possibly as Admin)

Download ' package_ubiquitous_bash-msw.7z ' from authenticated (ie. HTTPS) reputable (eg. GitHub) source.

Extract .

Run '`_setup_ubcp.bat`' .

You should now have a usable installation at 'C:\core\infrastructure\ubcp', desktop shortcuts, etc.




## Manual
Download 'package_ubcp-core.7z' from authenticated (ie. HTTPS) reputable (eg. GitHub) source.

Extract here at '`C:\core\infrastructure\ubcp`'.

Run '`C:\core\infrastructure\ubiquitous_bash\_setupUbiquitous.bat`' .

You should now have a usable installation at 'C:\core\infrastructure\ubcp', desktop shortcuts, etc.




# Dependencies

Although not strictly required, it is recommended to have a few native MSW programs installed with 'ubcp' (or whenever an ubiquitous_bash script may run under cygwin). These are searched for during startup, so if they are present, startup will be quicker.


'ykman' 'Yubico/YubiKey Manager' 

'nmap' 'Nmap'

'qalc' 'Qalculate'

'vncviewer' 'TigerVNC'

'kate' 'Kate/bin'


Other dependencies are still recommended, such as VBoxManage, since '_userVBox' is usable under MSW.
'VBoxManage' 'Oracle/VirtualBox'



Of these, 'ykman' in particular is **strongly encouraged**. YubiKeys are useful, well supported by 'ubcp', and the MSW GUI for YubiKey Manager is missing significant functionality (eg. to manage resident keys). However, beware that this software can cause permanent damage if misused (particularly by generating a new PIV attestation key which otherwise persists through resets).


If there are any other MSW dependencies, they will most likely be documented by the 'os/override/override_cygwin.sh' file.



# Hardware Improvements

Disabling Efficiency Cores and HyperThreading can improve performance ~3x.

Efficiency Cores are entirely a bad idea, because as Turing proved, it is not possible to know in advance whether a program will run long enough to benefit from performance cores before actually running the program long enough to cause a delay.

HyperThreading is less egregious, but still a >10% performance loss for many real-time (eg. VR Flight Sim) use cases.


# Other

## OpenSSH Beta Version

As of 2023-02-21 , ssh-keygen included with 'ubcp' is able to use FIDO based nondiscoverable (the easy kind) SSH keys. If you want to keep a copy of your shim on your security key device (aka. a discoverable key) so you don't have to transfer it (eg. by another USB flash drive), then you may want to get the beta version of OpenSSH to generate these. As a bonus, ' ssh-keygen -K ' does work as expected within ubcp, so it should be possible to download these.

https://github.com/PowerShell/Win32-OpenSSH/releases
