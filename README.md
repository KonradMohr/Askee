# Askee
Askee is a general purpose TUI library modified from the Termbox2 library to build TUI's with ease!

Example code:

```c
#include <string.h>
#define ASK_IMPL
#include "askee.h"

void renderwindow(void) {
    window your_window = ask_make_window(0, 0, ask_width(), ask_height(), ASK_DEFAULT, ' ');
    int pw = your_window.size_x - 15;
    int ph = your_window.size_y - 5;
    window panel = ask_make_panel(your_window, (your_window.size_x - pw) / 2, (your_window.size_y - ph) / 2, pw, ph, ASK_DEFAULT, ' ');
    ask_add_border(your_window, ASK_ORANGE, ASK_DEFAULT, "rounded");
    ask_add_border(panel, ASK_ORANGE, ASK_DEFAULT, "rounded");
    char message[] = "hello world!";
    ask_draw_text(panel, (panel.size_x - strlen(message)) / 2, (panel.size_y / 2) - 1, ASK_LIGHT_BLUE, ASK_DEFAULT, message);
    ask_present();
}

int main(void) {
    ask_init();
    renderwindow();
    while (1) {
        if (ask_key_down(KEY_ESC)) {
            ask_shutdown();
            break;
        }
        usleep(16000);
    }
}
```

This just makes a window the same size of the terminal, makes a panel inside of it in the center, then prints "hello world!" in light blue coloring, smack dab in the center of the screen.

As you can see, it is quite basic on the surface, but what you can do with it is much more expansive than this, you can make UI's for applications, or even build games! (this was its original purpose until it started to look like a actual TUI engine!)

# INSTALL
Because of how the input is managed, this is **A LINUX ONLY SOFTWARE!!!** But I hope to add windows support very soon.

Just run `git clone https://github.com/KonradMohr/Askee.git` and put the `askee.h` file in whatever project you want it to work with!
Then simply call:
```c
#define ASK_IMPL
#include "askee.h"
```
and you will be on your merry way!

# Docs
No documentation have been created at the moment as this project is brand new. That said, I will work on it when I have time.

# Extra
Unlike many of my other projects, I wrote the code myself. The only things I used AI for was mass renaming, color adding, bug fixing things such as syntaxt or logic errors, and guiding (I am pretty new to C). Otherwise, the code is made by me.
