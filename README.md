# 🧩 Autoselector (PROS V5)

A simple LVGL autonomous selector you can drop into a PROS project as a **prebuilt** library. Made by Rian Chadha | 4610P. Please DM me on Discord (rianchad) if you have any questions / you spot an error!


---

## 📦 Install procedure

1. Download the release zip (on the rihght) titled `autoselector-v1.0.0.zip`
2. Open it — you’ll see an `autoselector/` folder
3. Copy these into your PROS project (merge folders):

- `autoselector/firmware/autoselector.a` → `firmware/autoselector.a`
- `autoselector/include/autoselector/autoselector.hpp` → `include/autoselector/autoselector.hpp`

That’s it. You do **not** need any `.cpp` files from this library.

---

## ✅ 1) Install (copy 2 things)

1. Download the release zip (example: `autoselector-v1.0.0.zip`)
2. Extract it (you will see an `autoselector/` folder)
3. Copy into your PROS project (merge folders):

- `autoselector/firmware/autoselector.a` → `firmware/autoselector.a`
- `autoselector/include/autoselector/autoselector.hpp` → `include/autoselector/autoselector.hpp`

---

## 🧰 2) Configure (copy/paste file)

Create a new file in YOUR robot project:

- `src/autoselector_config.cpp`

Paste this in, then edit the names/colors + your auton functions:

```cpp
#include "main.h"
#include "autoselector/autoselector.hpp"

// 1) EDIT THESE
static const char* const AUTON_FULL[] = {
  "Right 7 BALL",
  "Right Solo AWP",
  "Left Wing Push",
  "Skills",
};

static const char* const AUTON_SHORT[] = {
  "R 7",
  "R AWP",
  "L WING",
  "SKILLS",
};

// Colors are 0xRRGGBB (optional). If you don’t want any colors, delete this array and set cfg.colors_hex = nullptr.
static const std::uint32_t AUTON_COLORS[] = {
  0x2B6CB0,
  0x0B5ED7,
  0x3A6B35,
  0xDD6B20,
};

static constexpr std::size_t AUTON_COUNT = sizeof(AUTON_FULL) / sizeof(AUTON_FULL[0]);

// 2) Call this from initialize()
void start_autoselector() {
  autoselector::Config cfg;
  cfg.count = AUTON_COUNT;
  cfg.names_full = AUTON_FULL;
  cfg.names_short = AUTON_SHORT;     // set to nullptr if you want full names on buttons
  cfg.colors_hex = AUTON_COLORS;     // set to nullptr if you want default colors
  cfg.initial_index = 0;
  cfg.show_lock_toggle = true;
  autoselector::start(cfg);
}

// 3) Call this from autonomous()
void run_selected_auton() {
  switch (autoselector::selected_index()) {
    case 0: /* right_safe(); */ break;
    case 1: /* right_awp(); */ break;
    case 2: /* left_safe(); */ break;
    case 3: /* skills(); */ break;
    default: break;
  }
}
```

---

## 🏁 3) Use it (2 lines in main.cpp)

In your `src/main.cpp`:

- In `initialize()` add: `start_autoselector();`
- In `autonomous()` add: `run_selected_auton();`

---

## 🧠 Common mistakes

- Keep the auton name arrays `static` (they must live forever).
- Make sure `cfg.count` matches the number of names.
- Colors must be `0xRRGGBB`.
