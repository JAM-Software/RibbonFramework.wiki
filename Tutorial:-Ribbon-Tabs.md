<h2>Tabs</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_tab.gif" alt="Tab" width="83" height="39" align="left" />A ribbon Tab host the ribbon Groups, which host the ribbon Controls. You can only add tabs to the root &quot;Ribbon&quot; node.<br /><br/>
			<h2>Groups</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_tab_group.gif" alt="Group" width="101" height="101" align="left" />A ribbon Tab contains 1 or more groups. A Group contains the actual controls. A group has two additional properties: <strong>Size Definition</strong> and <strong>Custom Size Definition</strong>. In one of the following pages of this tutorial will go into the subject of <a href="scaling.shtml">sizing and scaling</a> in detail.<br /><br/><br/><br/><br/>
			<h2>Buttons</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_button.gif" alt="Buttons" width="106" height="124" align="left" />Buttons are the most commonly used controls. They are used for large and small buttons on the ribbon, as well as menu-items in popup menus and the application menu.<br /><br /><br /><br /><br /><br /><br />
			<h2>Toggle Buttons</h2>
			<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_togglebutton.gif" alt="Toggle buttons" width="93" height="82" align="left" />These buttons can be toggled on and off. You can use these control for individual toggle buttons (similar to the Bold, Italic and Underline buttons in the Font group of WordPad) as well as for grouped toggle buttons (like the Align Left, Center, Right buttons for paragraph alignment).<br clear="all"/>
			<br/>
			<h2>Drop-Down Buttons</h2>
			<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_dropdownbutton.gif" alt="Dropdown button" width="149" height="144" align="left" />A drop-down button will display a drop-down menu when you click on it. To add menu items to the drop-down menu, right-click the button in the tree view and select the type of control you want to add to the drop-down menu. You cannot only add other buttons (or toggle or drop-down buttons), but also checkboxes, drop-down galleries and color pickers and menu groups. All of these will be discussed later below.<br clear="all"/>
			<br />
			<h2>Split Buttons</h2>
			<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_splitbutton.gif" alt="Split button" width="54" height="72" align="left" />A Split Button is a combination of a Button and a Drop-Down Button. The top part of the control acts as a regular button, while the bottom part of the control will show a drop-down menu when clicked. In the tree view, a Split Button has two sub-nodes called &quot;Button (Top) Item&quot; and &quot;Items&quot;. To select the command to use for the top part, first go to the Split Button node and select the type of control you want to use for the top part:
			<p><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_properties_splitbutton.gif" width="380" height="74" alt="Split Button Properties" /></p>
			<p>Then, the button will appear in the tree view as a sub-node of the &quot;Button (Top) Item&quot; node.<br />
				To add items to the drop-down menu, right-click the &quot;Items&quot; node. <br clear="all"/>
			</p>
			<h2>Check Boxes</h2>
			<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_checkbox.gif" alt="Check Box" width="101" height="101" align="left" />A Check Box is just what the name suggests. <br clear="all"/>
			<br/>
			<h2>Combo Boxes</h2>
			<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_combobox.gif" alt="Combo Box" width="157" height="101" align="left" />A Combo Box is similar to a regular Delphi Combo Box.
	You can specify the following additional properties: <br clear="all"/>
	<ul>
		<li><strong>Editable</strong>: whether the user can enter text in the combo box. If not, the user can only select items from the list.</li>
		<li><strong>Resizeable</strong>: whether the user can resize the drop-down list vertically.</li>
		<li><strong>Auto-complete enabled</strong>: whether the combo box will use auto-completion.</li>
	</ul>
	<p>Note that you cannot specify the items in the combo box here. Those need to be supplied at run-time. </p>
	<h2>Spinners</h2>
	<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_spinner.gif" alt="Spinner" width="84" height="30" align="left" />A spinner allows to user to enter numerical values either through text input or by using the spinner buttons.<br clear="all"/>
	<br/>
	<h2>Galleries</h2>
The Ribbon Framework supports 3 types of galleries: Drop-Down Galleries, Split Button Galleries and In-Ribbon Galleries:
<table border="0">
	<tr>
		<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_dropdowngallery.gif" alt="Drop-Down Galleries" width="140" height="240" align="left" /></td>
		<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_splitbuttongallery.gif" alt="Split Button Gallery" width="172" height="198" /></td>
		<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_inribbongallery.gif" width="165" height="68" alt="In-Ribbon Gallery" /></td>
	</tr>
	<tr>
		<td><strong>Drop-Down Gallery</strong></td>
		<td><strong>Split Button Gallery</strong></td>
		<td><strong>In-Ribbon Gallery</strong></td>
	</tr>
</table>
<p>A Drop-Down Gallery is similar to a Drop-Down Button, but it shows a gallery on drop-down instead of a menu. Likewise, a Split Button gallery is similar to a Split Button, but shows a gallery on drop-down instead of a menu. Finally, an In-Ribbon Gallery shows the gallery directly inside the ribbon.</p>
<p>All galleries have the following additional properties:</p>
<ul>
	<li><strong>Gallery Type</strong>: whether the gallery will show Items (like the examples above) or Commands. Items will be shown as images with optional text, while Commands will be shown as menu items.</li>
	<li><strong>Text Position</strong>: where the text of each item is displayed relative to its image (Top, Left, Right, Bottom, Overlap or Hide).</li>
	<li><strong>ItemWidth/ItemHeight</strong>: width and height of the gallery items. Use -1 for default or automatic width/height.</li>
	<li><strong>Has Large Items</strong>: check this if the gallery displays large items instead of small items.</li>
	<li><strong>Layout Type</strong>: how the items are laid out in the gallery:
		<ul>
			<li><strong>Default layout</strong>: let the Ribbon Framework determine the layout.</li>
			<li><strong>Vertical layout</strong>: items are laid out vertically in one column (as in the Drop-Down Gallery image above). You can specify the number of rows in the drop-down (or -1 for default) and whether to drop-down list shows a vertical gripper to resize the list.</li>
			<li><strong>Flow layout</strong>: items are laid left-to-right and top-to-bottom (as in the other images above). You must specify the number of columns and you can optionally specify the number of rows. You can also give the drop-down list a vertical gripper (for vertical resizing), a corner gripper (for resizing in two dimensions) or no gripper.</li>
		</ul>
	</li>
</ul>
<p><strong>In-Ribbon </strong>galleries have the following extra properties:</p>
<ul>
	<li><strong>Min Columns Large</strong>: the minimum number of columns that the gallery displays in the Large group layout, before switching to Medium.</li>
	<li><strong>Min Columns Medium</strong>: the minimum number of columns that the gallery displays in the Medium group layout, before switching to Small.</li>
	<li><strong>Max Columns Medium</strong>: the maximum number of columns that the gallery displays in the Medium group layout, before switching to Large layout.</li>
	<li><strong>Max Columns</strong>: the maximum number of columns that the gallery displays, for example, in the Large group layout drop-down.</li>
	<li><strong>Max Rows</strong>: the maximum number of rows for the layout of gallery items. </li>
</ul>
<h2>Drop-Down Color Pickers</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_dropdowncolorpicker.gif" alt="Drop-Down Color Picker" width="182" height="301" align="left" />A Drop-Down Color Picker lets you select a color in a variety of ways. You can select a color from a collection of theme colors, standard colors or highlight colors.
<p>At run-time you can change the colors that are displayed in the Theme colors and Standard colors sections. At run-time, you can also change all the captions and tooltips that are displayed in the drop-down.</p>
<p>Also, when the user selects a color, the bar at the bottom of the image icon will reflect the selected color (in this example, this is the green bar below the Paint Bucket image).</p>
<p>With the Ribbon Designer, you can customize the color picker with the following properties:</p>
<br clear="all"/>
<ul>
	<li><strong>Color Template</strong>: select one of three available layout templates:<br />
		<table border="0">
			<tr>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_theme_colors.gif" width="182" height="237" alt="Theme Colors" /></td>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_standard_colors.gif" width="124" height="194" alt="Standard Colors" /></td>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_highlight_colors.gif" width="152" height="126" alt="Highlight Colors" /></td>
			</tr>
			<tr>
				<td><strong>Theme Colors</strong></td>
				<td><strong>Standard Colors</strong></td>
				<td><strong>Highlight Colors</strong></td>
			</tr>
		</table>
	</li>
	<li><strong>Chip Size</strong>: whether the drop-down shows small, medium or large size color swatches.</li>
	<li><strong>Columns</strong>: number of columns of color swatches (0 for default).</li>
	<li><strong>Recent Color Rows</strong>: whenever a user selects a custom color (that is not part of the displayed color swatches), it will add the color to a &quot;Recent colors&quot; section. Use this property to determine how many rows to display for this section (0 for default).</li>
	<li><strong>Standard Color Rows</strong>: number of rows for the Standard colors section.</li>
	<li><strong>Theme Color Rows</strong>: number of rows for the Theme colors section.</li>
	<li><strong>Automatic Color button visible</strong>: whether the &quot;Automatic&quot; option is available.</li>
	<li><strong>No Color button visible</strong>: whether the &quot;No color&quot; option is available.</li>
</ul>
<h2>Font Controls</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_font.gif" alt="Font Control" width="232" height="139" align="left" />The Font Control is a ready-to-go collection if ribbon controls that you can use to select font properties. There are two different kinds of font controls. When a font control is added to a popup mini toolbar, it will show up as a limited control where you can just select a font, size and Bold or Italic. When a font control is added to a ribbon, you get a more complete selection of controls.
<p>The following properties are available for both font control types:</p><br/>
<ul>
	<li><strong>Minimum/Maximum font size</strong>: the minimum and maximum font size the user can select. This also limits the number of font sizes available in the Font Size combo box.</li>
	<li><strong>Show True Type only</strong>: whether the font list will show only True Type fonts.</li>
	<li><strong>Show vertical fonts</strong>: whether the font list will also show vertical fonts.</li>
</ul>
<p>The full-blown font control has these additional properties:</p>
<ul>
	<li><strong>Font Type</strong>: the template to use for the font control:<br />
		<table border="0">
			<tr>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_font_only.gif" width="159" height="101" alt="Font only" /></td>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_font_with_color.gif" width="232" height="101" alt="Font with Color" /></td>
				<td valign="bottom"><img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_rich_font.gif" width="232" height="101" alt="Rich Font" /></td>
			</tr>
			<tr>
				<td><strong>Font only</strong></td>
				<td><strong>Font with Color</strong></td>
				<td><strong>Rich Font</strong></td>
			</tr>
		</table>
	</li>
	<li><strong>Strikethrough button visible</strong>: whether the Strikethrough button will be available. It is visible by default in all templates. You can only turn it off in the Rich Font template.</li>
	<li><strong>Underline button visible</strong>: whether the Underline button will be available. It is visible by default in all templates. You can only turn it off in the Rich Font template.</li>
	<li><strong>Highlight button visible</strong>: whether the Text Highlight Color button will be available. It is visible by default in the Font with Color and Rich Font  templates. You can only turn it off in the Rich Font template. It will never be available in the Font Only template.</li>
</ul>
<h2>Control Groups</h2>
<img src="https://raw.githubusercontent.com/TurboPack/RibbonFramework/master/Doc/screenshot_control_group.gif" alt="Control Group" width="101" height="30" align="left" />Use a Control Group to group multiple similar subcontrols together. For example, in WordPad you could use a control group to group the 4 paragraph alignment buttons together.
<p>With the main ribbon tabs completed, we will look next at Context Popups.</p>
<p><a href="contextpopups.shtml">Next: Context Popups</a>		</p>