# Portable Script

Begin with package_ubiquitous_bash-msw.7z . Edit and compile, or use the lean, compressed, or similar scripts. Configure and refresh anchor scripts to run script functions from same program (combined batch and bash script with appropriate comment characters) from either Cygwin/MSW or GNU/Unix.



# Setup

Download 'package_ubcp-cygwinOnly.tar.xz' from authenticated (ie. HTTPS) reputable (eg. GitHub) source.

Extract to C:\core\infrastructure\ubcp .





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
