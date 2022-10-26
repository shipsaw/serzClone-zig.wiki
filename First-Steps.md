### First Steps
***
Reverse-engineering the algorithm is made easier by the fact that we can run serz.exe back and forth from bin -> xml -> bin as many times as we need to see how the files correspond.  We will begin by looking at the bin file for a scenario, looking at the beginning of the xml version we can see the general outline of the beginning of the file
<br/><br/>
![image](https://user-images.githubusercontent.com/20023570/197926547-d06ad767-cba0-493b-bf2d-84588ca21c2e.png)
<br/><br/>
There is the usual xml header boilerplate, a root node with some schema information, and various types of child nodes following. To compare this with the bin version, we can dump the hex contents using linux's "hexdump" tool.  With the command
`hexdump -C <fileName.bin> | less`
`we can get the hex values and corrisponding ascii characters piped into the "less" utility
<br/><br/>
![image](https://user-images.githubusercontent.com/20023570/197927045-42024b5b-8e53-4aeb-a603-54d70bfa1ccb.png)
<br/><br/>
## The Header
The first few lines of the program identify the file as a TSC bin file.  Every bin file has the characters `S E R Z`, followed by the values `0x00, 0x00, 0x01, 0x00`.  The purpose of the last 4 bits are yet unknown, and seem to be the same across various files
## The FF50 Node
The next few bytes we see indentify the first node we will learn about, the FF50 node.  This node is characterized by several properties:
* The node name
* The node Id number
* The number of children of the node<br/>
Lets look at the first few bytes to begin to understand it's encoding<br/><br/>
![image](https://user-images.githubusercontent.com/20023570/197927842-c344a214-7c74-402b-a3a5-ac69d6cc2b37.png)
<br/>
`FF` In bin files is an important value; it signifies certain metadata about the file based on where it is found, and is generally omitted from representing data itself.  In this context, `FF 50` indicates that we are about to reach a node of type 50, so we should expect a certain byte pattern to follow.<br/><br/>
The next piece of information is the node name.  In our case we see the characters `FF FF`.  These two hex values _always_ indicate that we are about to see a new string (one that has not yet been cached by serz). Following this information `0a 0 0 0` is the name _length_, in this case it's a little-endian encoding of the decimal number '10'.  Following this is the ascii encoding of the name<br/>
![image](https://user-images.githubusercontent.com/20023570/197928742-1412f92b-148f-49a0-8eb0-ed3992222e55.png)
<br/>


