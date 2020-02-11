# Welcome to the project WIKI page of Protocol Customization :tada: :tada: :tada:!


# Motivation of this project

The implementations of network protocols are often "*bloated*" due to various users' needs and complex environment for deployment. The continual expansion of program features contribute to not only growing complexity but also increased the attack surface, making the maintenance of network protocol security very challenging. 

# Composition of this project

In this project, we have proposed several approaches for automated customization and vulnerability detection of network protocols: **CustomPro**, **DamGate** and **yFuzz**. 

# CustomPro

In CustomPro, We adopt whole system emulation, dynamic tainting and symbolic execution to identify desired code from the original program binaries, then leverage binary rewriting techniques to create a customized program binary that only contains the desired functionalities. 

:arrow_right: **[Go to page](https://github.com/yuroc5390/ProtocolCustomization/wiki/CustomPro)**




[//]: <> (# DamGate)

[//]: <> (In order to manage the program features after the *debloating*, we propose another binary customization framework, DamGate, to guard the program feature execution on the fly.)


[//]: <> (**[Go to page](https://github.com/yuroc5390/ProtocolCustomization/wiki/DamGate)**)



# yFuzz

Also, we have designed a stateful protocol fuzzer that aims to efficiently locate the vulnerabilities residing deep in the stateful protocols.


:arrow_right: **[Go to page](https://github.com/yuroc5390/ProtocolCustomization/wiki/yFuzz)**

# Publications and slides

Publications :books: and presentation slides :movie_camera: related to the above-mentioned projects are [here](https://github.com/yuroc5390/ProtocolCustomization/tree/master/Publications%26Slides) :thumbsup:.

# Contacts

[Tian Lan](https://www2.seas.gwu.edu/~tlan/)

[Guru Venkataramani](https://www2.seas.gwu.edu/~guruv/)

[Yurong Chen](https://www.linkedin.com/in/yuroc/)





