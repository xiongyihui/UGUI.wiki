# Get Started with uGUI
## Minimum Requirements
+ a C function to draw pixel on target display

```
#include "ugui.h"

UG_GUI oled;

void draw_pixel(UG_S16 x, UG_S16 y, UG_COLOR c)
{
    // ...
}

int main()
{
    UG_Init(&oled, draw_pixel, 128, 64);
    UG_SelectGUI(&oled);

    while (1) {
        // UG_TouchUpdate(x, y, touch_state);
        UG_Update();

        // do something else
    }
}
```



