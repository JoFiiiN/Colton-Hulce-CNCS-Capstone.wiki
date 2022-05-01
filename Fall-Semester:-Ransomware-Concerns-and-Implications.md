# Concerns and Implications 1

## Legal Concerns - Creating Safe Demonstrations

### Concerns:
> My biggest concern with this project is ensuring that we operate our testing within the boundaries of the law. While it is certainly legal to test ransomware on your own machine/VM, there are certain precautions we have to ensure we meet so that we aren't violating any laws([VTs Laws](https://legislature.vermont.gov/statutes/chapter/13/087)). Given the nature of our project, the likelihood of us actually breaching any of them is incredibly slim, but regardless is still a precaution we have to take into consideration. The biggest ways to help mitigate this issue are things such as: ensuring minimal network connection, ensuring the environment is secure so that no real data is at risk, ensuring that the ransomware we choose to test is benign and that we are monitoring any network activity from the target machine.

### Sources:
> These sources show off the specific laws within Vermont around cybercrime as well as steps to prevent any significant damage/data loss when testing ransomware. By using these sources, we get a solid scope of what to do, and what to watch for when we get into testing/demonstration creation. One piece is from Redmond Magazine, written by Brien Posey, where he details how he uses Hyper-V environments for Ransomware testing. This gives us solid techniques to keep in mind. The other is the laws within Vermont regarding cybercrime. This gives us the scope of what falls under legal and illegal, so we have a better understanding as to where the lines are (although I would like to avoid pushing the lines in the first place).

### Citations:
> Posey02/09/2021, B. (2021, February 9). How to safely use a Hyper-V VM for ransomware testing. Redmond Mag. Retrieved October 25, 2021, from https://redmondmag.com/articles/2021/02/09/hyperv-vm-for-ransomware-testing.aspx. 

> State of Vermont (n.d.) _Title 13: Crimes and Criminal procedure, Chapter 87: Computer Crimes_. Vermont General Assembly. Retrieved October 25, 2021, from https://legislature.vermont.gov/statutes/chapter/13/087.

# Concerns and Implications 2

## Safety Concerns

### Concerns:
> My biggest concern with this project is that we end up providing people with too much information, and someone chooses to use it in a negative way. While I feel this is extremely unlikely, someone may see how easy it really is to spread ransomware and decide to utilize the knowledge of what attackers will attempt to do as a way to springboard their way into creating/utilizing ransomware maliciously.

### Mitigations:
> This is a concern that is difficult to mitigate, as much of it is dependent on the actions of others that are out of our control. One way to mitigate this problem could be to phrase things in such a way that it will be clear what to watch out for, but ensure we don't give too much technical detail on how it works from the attacker's point of view. Another mitigation method would be to show off the significant damage it can do to individuals affected by ransomware. This was already a part of the project as we are talking to small organizations, but making sure we express the damage that can be done to individuals should be especially important.