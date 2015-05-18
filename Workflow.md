CnC-OCR Workflow and Toolchain Overview
=======================================

## The CnC programming model

CnC is a *programming model* rather than a *programming language*.
There are many implementations of the CnC model in many programming languages,
including the C-based implementation built on OCR.

In CnC, programs are expressed in graph form.
The CnC programmer decomposes an application into *item collections*, which represent data, and *step collections*, which represent computation.
Item and step instances comprise the nodes of the CnC graph, while the edges represent data and control dependencies among the nodes.

Although these core concepts of the CnC model are common among the many implementations of the CnC model, code written for individual implementations may not be compatible. For example, [Intel CnC](https://icnc.github.io/)—the flagship implementation of the CnC model—has a very different feature set from CnC-OCR. For a more detailed overview of the flavor of the CnC model used in CnC-OCR, please see this [introduction to CnC (pdf)](https://wiki.rice.edu/confluence/download/attachments/17735877/CnC%20Overview.pdf).