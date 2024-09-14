# Introduction

According to the [WineHQ](http://wiki.winehq.org/DirectPlay), IE Games
use DirectPlay to connect for multiplayer functionality. Additionally,
they list specific versions of DPlay for different games, however it
appears from my research that the DPlay version used varies not by the
game, but the version of DirectX installed. For the purposes of my this
article and my research, the DirectX/DPlay version I am using is 9. I do
plan to look at other and mixed DPlay versions once DPlay v9 and the
underlying IE packets are well understood.

Initially, I will work though each game in release order and treat each
as a separate protocol. Once done, this document and protocol will be
organized into more appropriate shared and unique components.

For reference, I will be using [MSDN Documention for
DirectPlay](http://msdn.microsoft.com/en-us/library/jj712081.aspx),
[Wireshark](http://www.wireshark.org/) and, as a hunch, I'll probably be
using the [IE
Formats](http://gemrb.org/iesdp/file_formats/ie_formats/index.htm)
documented here already.

# Baldur's Gate 1

For the purposes of this section, I am using Baldurs Gate with ToSC
expansion installed; Version 1.3.5521.

# Protocol code reverse engineering
https://github.com/Jaywalker/iemitm

# Notes
Migration from SoA to ToB sets StartMP = 1 for multiplayer games.