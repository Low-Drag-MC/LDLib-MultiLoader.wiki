We will breifly inllustrates tags in the xml.

## generic attributes
```xml
<page>
  <xxx top-margin="10" bottom-margin="10">
  <!--margin is a generic property that represents the amount of space reserved between the previous component and the next component. The default is 0.-->
  </xxx>
</page>
```

## Header
```xml
<page>
    <h1>Title H1 <lang key="ldlib.author"/></h1> <!-- tag <lang/> can be used to load text according to the lang key -->
    <h2>Title H2</h2>
    <h3>Title H3</h3>
    <!-- attributes-->
    <h1 space="2" font-size="9" isCenter="false" isShadow="true"> <!-- space: row spacing-->
</page>
```

## Blank
```xml
<page>
    <br height="20"/> <!--blank height-->
</page>
```

## Text
```xml
<page>
    <text>
        Lorem ipsum dolor sit amet, consectetur adipisicing elit,
        <style underlined="true" link="ldlib:test_node2">
            link to node2
        </style>
        sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
        <style color="#ffff0000" hover-info="hover tooltips">
            Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi
            ut aliquip ex ea commodo consequat.
        </style>
        <br/>
        Duis aute irure dolor in reprehenderit
        in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
    </text>
    <!-- attributes-->
    <text space="2" isCenter="false">
        <br/> <!--new line-->
        <lang key="ldlib.author"/> <!-- used to load text according to the lang key -->
        <style color="#ffffffff" bold="false" italic="false" underlined="false" strikethrough="false" obfuscated="false"> 
            <!--The style of the text in the range-->
        </style>
        <style hover-info="hover tooltips" link="ldlib:my_node_2"> 
            <!--link will jump to the given node while click-->
        </style>
    </text>
</page>
```

## Image
```xml
<page>
    <image width="160" height="40" type="resource" top-margin="10" bottom-margin="10" url="gtceu:textures/gt_logo_long.png" hover-info="tooltips">
        <!-- same as the text tag here -->
        description of the image.
    </image>
    <image width="100" height="100" type="item" url="minecraft:stone"/>
</page>
```