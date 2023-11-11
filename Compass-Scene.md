### Introduction

Compass Scene is inspired by the ponder. The difference is that you don't need to write code, and all scenes can be implemented through `xml`. This page details how to configure a scene.

***

### `<Frame/>`
The compass scene consists of many `<frame>`. `<frame>` refers to a chapter/section of the scene animation.

The user can jump back and forth between frames, but not to a specific moment of animation within the frame.
```xml
<page>
    <compass>
        <frame>
            <description>F1</description>
        </frame>
        <frame>
            <description>F2</description>
        </frame>
        <frame>
            <description>F3</description>
        </frame>
    </compass>
</page>
```