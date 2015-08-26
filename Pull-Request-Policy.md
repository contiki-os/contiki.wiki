**This page is obsolete**, please now refer to https://github.com/contiki-os/contiki/wiki/Code-Contributions#pull-request-merging-policy

Pull Request Policy
====================

Contributions of patches to Contiki should be made through the [Pull Request](https://help.github.com/articles/using-pull-requests) mechanism via Github. This page roughly explains the steps that a pull request will go through. Note, however, that this is primarily just an organizational structure and not a rigid set of rules.

Before submitting a pull request - make sure that the code follows the [[Code Contributions]] guidelines.

Submission
----------

When submitted, the Pull Request will automatically notify members of the Contiki-OS organization: a.k.a the merge team. Even members of the merge team must submit their patches via Pull Requests.

The current members of the merge team are (in an order :) ): 

* Adam Dunkels [@adamdunkels](https://github.com/adamdunkels)
* Fredrik Österlind [@fros4943](https://github.com/fros4943)
* Nicolas Tsiftes [@nvt](https://github.com/nvt)
* Oliver Schmidt
* George Oikonomou [@g-oikonomou](https://github.com/g-oikonomou)
* Mariano Alvira
* Robert Quattlebaum
* Antonio Liñán [@alignan](https://github.com/alignan)
* Benoît Thébaudeau [@bthebaudeau](https://github.com/bthebaudeau)
* Laurent Deru [@laurentderu](https://github.com/laurentderu)
* Simon Duquennoy [@simonduq](https://github.com/simonduq)

The Pull Request is then reviewed and feedback may be provided. Github provides some great tools for this. 

Pull requests require a certain number of "acks" before they can be merged by someone on the merge team. Also certain members are responsible for executing merges regarding particular topics. Executing a merge counts as an ack. Pulls may also be "nak'd" these are roughly treated as a veto --- a nak should be accompanied with specific feedback as to why the pull would be bad to accept.

Generally, code that has general in scope require 2 acks (2 acks should be treated as default). Some code requires more esoteric expertise and typically only require 1 ack; this is primarily used by platform and cpu maintainers to make unilateral updates.  

The specific guidelines follow:

### Core changes
Acks: >= 2

Merging members:
* Adam
* Fredrik
* Nicolas

Dirs:
* contiki/core
   + Adam
   + Fredrik
   + Nicolas
   + Oliver

### Build system
Acks: >= 2

Merging members:
* Adam
* Oliver
* Mar

### Cooja
Acks: >= 2

Merging members:
* Fredrik
* Adam

### Examples
Acks: >= 2

Merging members:
* various

### Tools (excluding cooja)
Acks: >= 2

Merging members:
* various

### Apps
Acks: >= 2

Merging members:
* various

### Platforms
* 8051 based platforms
   + George
* ARM CM3-based (CC2538, CC26xx)
   + George, Benoît, Antonio
* Remaining ARM based platforms 
   + Mariano
* MSP430 based platforms
   + Antonio
* AVR based platforms