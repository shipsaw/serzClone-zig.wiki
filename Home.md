### Reverse Engineering the serz.exe compression program included in Train Simulator Classic.


***

Resource files in Train Simulator Classic are recognizable by their ".bin" file extension, and attempting to open them up in a text editor will result in some interesting-looking text interspaced with ascii garbage values
<br/><br/>
![image](https://user-images.githubusercontent.com/20023570/197925014-a9556638-9dd9-4503-bfd0-c96cb2103cd4.png)
<br/><br/>
To do any real editing, one must send the file to the "serz.exe" program included in every TSC installation, which helpfully translates the file into some human-readable xml
<br/><br/>
![image](https://user-images.githubusercontent.com/20023570/197925281-9e41a968-c4f6-4d15-8d87-e512ab74fffd.png)
<br/><br/>
So how does this program work?  Obviously there must be some sort of translation between the bin file and the xml, but at first glance the relationship is not apparent, and as you look further down the bin file the recognizable strings disappear and the text appears increasingly chaotic.  I was interested in unravelling this mystery, and also viewed it as an opportunity to translate the files to the more internet-friendly json format for others to use
***