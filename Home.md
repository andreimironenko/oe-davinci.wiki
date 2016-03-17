# Introduction and aim of the project

TI DM36X/DM81XX are very powerful video SOCs. Both processors have got ARM core, video cores and a DSP. Initially these processors were supported in TI Arago (Angstrom based) OE(Open Embedded) distribution.
Unfortunately after Arago has migrated to Yocto project TI has dropped support of Davinci. The aim of this project is providing the previous generation of Arago OE distribution for TI Davinci processor family.

I know that there is a work in progress for getting kernel baseport to the mainstream linux but I can see some technical difficulties in this way. For example, getting up to date firmware for video cores and DSP. Although this is quite possible it might take significant amount of time. Therefore this project might help you to get immediately the linux distribution (although with a bit out of date 2.6.3X kernel) for the product based on TI Davinci family.

# Acknowledgement and Credits
* Texas Instrument for developing and releasing initial version of Arago OE project;
* Texas Instrument for excellent support of open source community;
* Hanover Displays Ltd for letting publish my work on Arago OE for Davinci;

