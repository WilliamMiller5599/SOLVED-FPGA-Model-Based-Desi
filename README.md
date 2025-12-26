Download Link: https://assignmentchef.com/product/SOLVED-FPGA-Model-Based-Desi

<p></p>
<p>
	<span><strong>FPGA&nbsp;Model-Based&nbsp;Design&nbsp;and </strong></span><span><strong>Verification&nbsp;of a&nbsp;Convolution&nbsp;Encoder</strong></span>
</p>

	<p>
		MSc Advanced&nbsp;Reconfigurable Systems and&nbsp;Designs
	</p>
	<p>
		<b>Aims and Objectives:</b>
	</p>
	<p align="justify">
		This exercise consolidates your understanding of model-based design through the practical design&nbsp;and&nbsp;implementation&nbsp;of&nbsp;a&nbsp;convolutional&nbsp;encoder&nbsp;widely&nbsp;used&nbsp;in&nbsp;today’s&nbsp;wireless&nbsp;communication&nbsp;systems. The recommended &nbsp;encoder follows IEEE practice as adopted by multiple wireless&nbsp;standards.&nbsp;It&nbsp;also tests your&nbsp;ability to&nbsp;solve&nbsp;real&nbsp;FPGA design&nbsp;problems&nbsp;and to&nbsp;work&nbsp;effectively&nbsp;in&nbsp;a team.&nbsp;By the end, you should&nbsp;be confident&nbsp;in&nbsp;designing&nbsp;other&nbsp;digital systems.
	</p>
	<p>
		<b>Background</b><b>&nbsp;</b><b>knowledge</b>
	</p>
	<p>
		Design&nbsp;and&nbsp;implement&nbsp;a&nbsp;convolutional&nbsp;encoder&nbsp;used&nbsp;in&nbsp;IEEE&nbsp;802.11&nbsp;or&nbsp;IEEE&nbsp;802.16&nbsp;standards.&nbsp;Please&nbsp;refer to the standards&nbsp;[1],&nbsp;[2].
	</p>
	<p>
		<b>Requirements / Tasks</b>
	</p>
	<p>
		<b>1. &nbsp;&nbsp;&nbsp;From specification to</b><b>&nbsp;</b><b>circuit</b>
	</p>
	<p align="justify">
		Using the encoder specification&nbsp;(polynomial and octal form) from&nbsp;the&nbsp;standard,&nbsp;derive&nbsp;the&nbsp;circuit&nbsp;and&nbsp;select the&nbsp;required&nbsp;components. Justify your&nbsp;decisions.&nbsp;Build&nbsp;a&nbsp;Simulink&nbsp;model to&nbsp;prove&nbsp;the&nbsp;functional design and explain&nbsp;how&nbsp;it&nbsp;meets the&nbsp;requirements.
	</p>
	<p align="justify">
		Present the generator polynomials in both forms and show the conversion steps (octal &nbsp;&nbsp;⇄&nbsp;polynomial),&nbsp;including&nbsp;constraint&nbsp;length&nbsp;and&nbsp;code&nbsp;rate.&nbsp;Include&nbsp;a&nbsp;small&nbsp;trellis/block&nbsp;diagram&nbsp;to&nbsp;illustrate taps.
	</p>
	<p>
		<b>2. &nbsp;&nbsp;&nbsp;Model</b><b>-</b><b>based design &amp;</b><b>&nbsp;</b><b>hardware verification</b>
	</p>
	<p align="justify">
		Design the selected convolutional encoder&nbsp;using System&nbsp;Generator for&nbsp;DSP&nbsp;(model-based&nbsp;flow)&nbsp;to further verify the encoder. Justify your design.&nbsp;Implement the&nbsp;design on&nbsp;FPGA&nbsp;hardware&nbsp;and&nbsp;verify&nbsp;using&nbsp;Hardware-in-the-Loop&nbsp;(HIL).
	</p>
	<p>
		<b>3.</b><b>&nbsp;&nbsp;&nbsp;</b><b>Synthesis, analysis </b><b>and improvement</b>
	</p>
	<p align="justify">
		Synthesis&nbsp;the&nbsp;design&nbsp;in&nbsp;Xilinx&nbsp;Vivado&nbsp;and&nbsp;analyse/discuss&nbsp;resource&nbsp;usage&nbsp;and&nbsp;speed.&nbsp;Evaluate&nbsp;performance, including any environmental and societal&nbsp;impacts.&nbsp;Identify the&nbsp;critical&nbsp;path;&nbsp;discuss&nbsp;techniques to&nbsp;improve the design to&nbsp;meet&nbsp;requirements and the drawbacks&nbsp;if timing&nbsp;is&nbsp;not&nbsp;met.
	</p>

<p>
	<b>4. &nbsp;&nbsp;&nbsp;RTL cross</b><b>-</b><b>check</b>
</p>
<p>
	Write VHDL to&nbsp;implement the convolutional encoder.&nbsp;Use the same&nbsp;binary&nbsp;input&nbsp;as&nbsp;in&nbsp;Simulink&nbsp;and compare&nbsp;results with the&nbsp;model-based design.
</p>
<p>
	<b>Challenge:</b>
</p>
<p>
	Create&nbsp;your&nbsp;own&nbsp;components using BlackBox in&nbsp;System Generator&nbsp;for DSP&nbsp;to replace library&nbsp;components.&nbsp;Re-implement your design and demonstrate equivalent&nbsp;results.
</p>
<p>
	<b>Suggestions</b>
</p>
<p align="justify">
	You&nbsp;are&nbsp;recommended to&nbsp;read&nbsp;a tutorial&nbsp;article or watch&nbsp;an&nbsp;introductory video&nbsp;on&nbsp;convolutional&nbsp;encoders [1]. More details on IEEE 802.11 and IEEE 802.16 can be found at [2], [3].&nbsp;Many&nbsp;textbooks&nbsp;explain convolutional coding clearly;&nbsp;it&nbsp;is&nbsp;relatively straightforward to&nbsp;understand.
</p>
<p>
	<b>Report</b>
</p>
<p align="justify">
	Submit a group&nbsp;report describing&nbsp;how you met the design&nbsp;requirements and discussing&nbsp;simulated&nbsp;and&nbsp;measured &nbsp;results &nbsp;by&nbsp;the&nbsp;deadline&nbsp;stated&nbsp;in&nbsp;the&nbsp;Assignment &nbsp;Briefing&nbsp;Sheet. &nbsp;Indicate&nbsp;each&nbsp;member’s contribution clearly. Each group should have a coordinator/group leader, and members&nbsp;should&nbsp;have different tasks.&nbsp;Each group should&nbsp;have 3–4&nbsp;members.
</p>
<p align="justify">
	Your&nbsp;report&nbsp;must&nbsp;be&nbsp;typed&nbsp;using&nbsp;the&nbsp;IEEE&nbsp;two-column&nbsp;journal&nbsp;template&nbsp;(template&nbsp;available&nbsp;on&nbsp;IEEE&nbsp;journals’ websites). Keep the report well-organised and concise, with no more than five pages&nbsp;(excluding appendix).
</p>
<p>
	In&nbsp;the&nbsp;report,&nbsp;show&nbsp;the&nbsp;full&nbsp;design&nbsp;process. All&nbsp;design&nbsp;decisions&nbsp;must&nbsp;be&nbsp;explained&nbsp;and justified.&nbsp;Details of the&nbsp;marking scheme are&nbsp;provided&nbsp;in the Assignment&nbsp;Briefing Sheet.
</p>
<p>
	<b>References:</b>
</p>
<p>
	[1]https://www.youtube.com/watch?v=o_iKfGlxwXw
</p>
<p>
	[2]https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=9363693
</p>
<p>
	[3]https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=8303870
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com