# Debugging a Vivado Device Description

Latest Revision: 20-05-08

**Contents**

[1. About 2](#_Toc39695785)

[2. Features 2](#_Toc39695786)

[3. GUI 3](#_Toc39695787)

[3.1. General 3](#_Toc39695788)

[3.2. Wires 4](#_Toc39695789)

[4. Examples 5](#_Toc39695790)

[4.1. Basic usage 5](#_Toc39695791)

[4.2. GUI to GOA 6](#_Toc39695792)

[4.3. Output formats 7](#_Toc39695793)

[4.4. Single tile 8](#_Toc39695794)

[4.5. Using the debugger to aid the addition of architecture 9](#_Toc39695795)

#

# 1. About

This document demonstrates how the command **ReadVivadoFPGA** may be ran in debug mode.

A Vivado Device Description file contains a large amount of data, not all of which is parsed into GoAhead by default. This allows for the binFPGA files to be small in size and quick to read and GoAhead to be more responsive overall. However, it is possible to setup GoAhead to parse in more data into its model and this can, in fact be highly customized through many GOA commands (You can find a complete list of these in the document &#39;Architecture Extras - Complete Reference&#39;). It is still difficult though, to be certain if we missed something. That&#39;s where the topic of this document comes handy.

# 2. Features

We can now parse a Vivado Device Description in &#39;Debug Mode&#39;. This is not a debugger in the traditional sense but perhaps simply a helper tool. The file is parsed as usual, but GoAhead will additionally output a debug text file that will contain the rejected data that was not added to the model. This may also be customized to include/ignore elements.

The functionality is presented through a set of new GOA commands:

- ReadVivadoFPGADebugger\_Setup
- ReadVivadoFPGADebugger\_AddWireInclude
- ReadVivadoFPGADebugger\_AddWireIgnore
- ReadVivadoFPGADebugger\_DeleteWireRegexes
- ReadVivadoFPGADebugger\_Reset

This is also completely supported by a GUI, located under &quot;File-\&gt;Debug Vivado Device Description&quot;.

![](RackMultipart20200509-4-1q2n76_html_264c0d5f5f6335aa.png)

# 3. GUI

The option [Debug Vivado Device Description] under [File] essentially executes [Open Vivado Device Description] with an extra step before. Next, we go through the elements of the interface.

## 3.1. General

![](RackMultipart20200509-4-1q2n76_html_26e8dba379c52743.png)

The &#39;General&#39; tab contains some general parameters about the output:

- **Path** – this is a path for the file that will be the output of the debugger.
- **Format** – this specifies the format of the data that will be written in the output file.
  - **Complete**
This format provides good readability at the expense of memory and run time. Good for manual inspection.
 Each wire is written in its own line, in the format:
_StartTile.StartPort-\&gt;EndTile.EndPort._
  - **Compact**
This format lowers memory usage and run time at the expense of readability.
 Here, all the wires of a single tile are written in one line, in the format:
_StartTile StartPort1-\&gt;EndTileA.EndPortA1 StartPort2-\&gt;EndTileB.EndPortB1 …_
- **ReadVivadoFPGA Options** – parameters for the command ReadVivadoFPGA.
  - **ExcludePipsToBidirectionalWiresFromBlocking**
Sets the equivalent parameter in the command. This is not required for the debugging and is recommended that it is left to its default disabled value as it may dramatically reduce the time required to run the command.

## 3.2. Wires

![](RackMultipart20200509-4-1q2n76_html_15e545cbf187914e.png)

In this tab we can customize the debugger to only consider/debug certain wires.

**Ignore wires with identical start and end locations**

The Vivado device description contains a &#39;wire&#39; entry for every pip, from the pip to itself. Unchecking this box will make the debugger consider and output these entries.

**Includes &amp; Ignores**

A wire is defined by the 4 elementary components: its &#39;start&#39; and &#39;end&#39; tiles and ports. We can specify whether we want to &#39;include&#39; or &#39;ignore&#39; a wire by writing regular expressions for these elements in the corresponding table in the image above.

In summary, a wire will be debugged if and only if:

- The wire **is** matched with any one entry in the &#39;Includes&#39; table.
- The wire **is not** matched with any entry in the &#39;Ignores&#39; table.

The above image represents the default setting with which all wires are included and none ignored.

# 4. Examples

In this section we go through some example workflows.

## 4.1. Basic usage

We open GoAhead and the Debugger GUI window and in the General tab select an output path. We leave the other options to their default values and proceed to the Wires tab.

![](RackMultipart20200509-4-1q2n76_html_45ee7803df9562f.png)

Now, suppose we want to see all of the wires which are by default not parsed into GoAhead, except the ones starting at BRAM or TERM tiles.

We expand the &#39;Ignores&#39; table and add the two entries, leave the other settings on default and press &#39;Apply&#39;:

![](RackMultipart20200509-4-1q2n76_html_ff45d1966ca69dc6.png)

## 4.2. GUI to GOA

There are 2 buttons we can press to end this window:

**Apply Debug Settings and proceed to ReadVivadoFPGA**

Clicking this will immediately execute the following commands:

![](RackMultipart20200509-4-1q2n76_html_a66b1f35297e7136.png)

Then, we will be prompted to select the Vivado device description path as usual.

_Note: If we now reopen the debugger window, it will be pre-populated with all the data we just entered._

**Reset and Disable Debugger**

This will execute the following command upon closing the window:

![](RackMultipart20200509-4-1q2n76_html_db7c414a6566b149.png)

All existing debugger settings will be deleted.

## 4.3. Output formats

We will press Apply to the above settings and proceed to choose a device path.

For this tutorial, we will use the device **xczu3eg-sbva484-1-e**.

After the parsing completes, we locate the output file:

![](RackMultipart20200509-4-1q2n76_html_13fea648ef61dabb.png)

Here are the first 30 of its 7.5 million lines:

![](RackMultipart20200509-4-1q2n76_html_b0ea76766951fd06.png)

Each line represents a wire which didn&#39;t make it from the Vivado device description to the GoAhead model.

_Note: Wires starting on tiles that contain &#39;BRAM&#39; or &#39;TERM&#39; in their names will not be contained in this file even if they didn&#39;t make it to the model, because we set the debugger to ignore them._

If we now repeat the same process but this time we choose the format &#39;Compact&#39;, we can compare the two outputs.

![](RackMultipart20200509-4-1q2n76_html_2b70ea75d2af8972.png)

The new file conveys the same data but we can see that it reduced in size by almost 25%. However, here is a small segment of its first line:

![](RackMultipart20200509-4-1q2n76_html_e434329b95400ba1.png)

Here, each line represents the wires of one tile, starting with the tile name which is present only that once in the whole file, followed by the wires, space-separated.

_Note: This format assumes that the Vivado device description provides the wires sorted by their tiles._

## 4.4. Single tile

We will now do a more targeted inquiry. Suppose we want to debug only a single specific tile.

We put the name of the tile in the includes, add no ignores and proceed.

![](RackMultipart20200509-4-1q2n76_html_b298174da6390ffa.png)

The output file (Format=Complete) will look something like this:

![](RackMultipart20200509-4-1q2n76_html_302aa9a903cc2c52.png)

It contains 1136 lines which means exactly that many wires of this tile were not added into the GoAhead model.

## 4.5. Using the debugger to aid the addition of architecture

We can use the debugger to help ourselves write the regular expressions required for the commands to add extra architecture into GoAhead. Suppose we want to add into the model the first 16 wires listed in the image above. The image makes it easy to see that a suitable expression capturing all of them would be something like &#39;.\*(CKEN|SRST|CLK)\d&#39;.

Now, we only need to know what those wires are going into and then we can proceed to add them. In Vivado, we can confirm that they are all going into BELs of type &#39;\wFF\d?&#39;:

![](RackMultipart20200509-4-1q2n76_html_995525b70a5bcdf0.png) ![](RackMultipart20200509-4-1q2n76_html_fdebd65bdb8a5bb.png)

We can now open GoAhead and execute the command:

**AddBELInwireIdentifierRegexp**
**FamilyRegexp** =UltraScale
**IdentifierRegexp\_BEL** =&quot;\wFF\d?&quot;
**IdentifierRegexp\_Wire** =&quot;.\*(?:CKEN|SRST|CLK)\d&quot;;

![](RackMultipart20200509-4-1q2n76_html_1744bce683a6ca65.png)

_Note: We need to add the &#39;?:&#39; in the expression to avoid group capturing, due to the way the command works. For more information, refer to the command&#39;s documentation._

_Note: The command will add matching wires for all tiles on the FPGA and not just our debug target INT\_X5Y150._

We then proceed to &#39;Debug Vivado Device Description&#39; like previously and in the debug output we can confirm that the targeted wires are no longer rejected and the file now contains 1120 lines.

![](RackMultipart20200509-4-1q2n76_html_9c0b1b5428ce9bc6.png)