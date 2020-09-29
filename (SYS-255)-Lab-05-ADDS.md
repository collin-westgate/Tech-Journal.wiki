_Learned a bit more about ADDS, mainly setting up OUs and group policies. Somewhat review but haven't done this in ages._  

Configured a sys255 OU and set it up with accounts, computers and groups along with GPOs specifying things like the recycle bin and ability to see the last users logged in.  

Learned about setting up OUs and GPOs, mainly.  

Configs to remember:  

gpresult /r to check user policies  

To check and ensure computer policy changes:  
gpupdate /force  
gpresult /scope computer /r  

_Extra Note: Plans for next week._  
My plan to prepare for next week's assessment is to essentially go back through everything I've done and make note of any non-obvious configurations or commands. For example, I'll probably write down exactly what I should do for the firewall since it's something I'm very unfamiliar with. In general, I'm most likely just going to jot down the general setup process I've gone through for each of the labs in order in a text document along with the major configurations to use as a reference point for what needs to get done and how.