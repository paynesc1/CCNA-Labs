Lab Objective:

The objective of this lab exercise is to configure back-to-back Serial interfaces between two Cisco routers. By default, router Serial interfaces receive their clocking information from an external device such as a CSU/DSU.

Lab Purpose:

Back-to-back Serial interface configuration is a fundamental skill. Because routers typically receive clocking from an external device such as a CSU/DSU, it is imperative to understand how to bring up a back-to-back Serial connection between two routers to set up your home lab, for example. As a Cisco engineer, as well as in the Cisco CCNA exam, you will be expected to know how to configure back-to-back Serial connections.

My Words:
This lab had us set up two routers
One was taking the place of the clocking functions, acting as our CSU/DSU
we confirmed which was which by using "show controllers (serial int)" and finding whcih had DTE (sending the clock rate info)
We used "clock rate" and set our desired clock rate
ADded ip addreses and pinged for connectivity
