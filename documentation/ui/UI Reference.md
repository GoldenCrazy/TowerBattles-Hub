Reference notes and patterns for CSL UI drawing.

This page collects UI rules, patterns, and examples that are helpful once you know the basics.

Read UI Fundamentals first.

Core principles
Y grows upward. Screen coordinates use (0, 0) at the bottom-left.

Start from screen rects. Use UI.get_safe_screen_rect() or UI.get_screen_rect(), then derive everything from those rects.

Push/pop pattern. Use defer for every push to avoid leaking UI state.

Mobile-first. Avoid hover-only interactions.

ASCII only. No emoji or Unicode in UI text.

UI must render in ao_late_update. This is required for correct interaction.

Quick start: a simple HUD button

Copy
Player :: class : Player_Base {
    ao_late_update :: method(dt: float) {
        if this->is_local_or_server() {
            draw_my_hud(this);
        }
    }
}

draw_my_hud :: proc(player: Player) {
    rect := UI.get_safe_screen_rect()
        ->bottom_right_rect()
        ->grow(40, 150, 40, 150)
        ->offset(-50, 50);

    bs := UI.default_button_settings();
    ts := UI.default_text_settings();

    if UI.button(rect, bs, ts, "Action").clicked {
        do_action(player);
    }
}
Basic drawing
Quads and images

Copy
draw_ui :: proc() {
    rect := UI.get_screen_rect()->center_rect()->grow(100); // 200x200
    texture := get_asset(Texture_Asset, "my_icon.png");
    UI.quad(rect, texture);

    // With color tint (RGBA 0-1)
    UI.quad(rect, texture, {1, 0, 0, 0.5});

    // Solid color using the white sprite
    UI.quad(rect, core_globals.white_sprite, {0, 0, 0, 0.75});
}
Text

Copy
draw_text :: proc() {
    rect := UI.get_screen_rect()->center_rect()->grow(200, 300, 50, 300);

    ts := UI.default_text_settings();
    ts.size = 48;
    ts.color = {1, 1, 1, 1};
    ts.halign = .CENTER;
    ts.valign = .CENTER;

    UI.text(rect, ts, "Hello, World!");

    score := 1500;
    UI.text(rect, ts, "Score: %", {score});

    pct := 67;
    UI.text(rect, ts, "% %%", {pct}); // "67 %"

    // Returns the actual rendered rect
    actual_rect := UI.text_sync(rect, ts, "Dynamic text");
}
Layouting: start from rects

Copy
layout_example :: proc() {
    screen := UI.get_screen_rect();
    safe := UI.get_safe_screen_rect();

    center := screen->center_rect();
    top_left := screen->top_left_rect();
    bottom_right := screen->bottom_right_rect();

    button_rect := center->grow(50, 150, 50, 150);
    icon_rect := center->grow(64);
}
Use cut for layout
The cut functions must be used for layouting when placing multiple UI elements:


Copy
draw_panel :: proc() {
    rect := UI.get_safe_screen_rect()->inset(20);

    header := rect->cut_top(80);
    footer := rect->cut_bottom(60);
    body := rect;

    UI.quad(header, core_globals.white_sprite, {0.1, 0.1, 0.1, 0.8});
    UI.quad(footer, core_globals.white_sprite, {0.1, 0.1, 0.1, 0.8});
    UI.quad(body, core_globals.white_sprite, {0.05, 0.05, 0.05, 0.8});
}
Auto-scaling and unscaled rects
Rect functions are scaled by UI.get_current_scale_factor() (based on 1080p).

If you need exact pixel values, use the _unscaled variants:


Copy
layout_with_unscaled :: proc(window_rect: Rect) {
    list_item := window_rect->top_rect()->grow_bottom(20);

    for item: items {
        draw_item(list_item, item);

        // Use unscaled offset with computed pixel values
        list_item = list_item->offset_unscaled(0, list_item->height());
    }
}
Buttons

Copy
draw_buttons :: proc() {
    rect := UI.get_safe_screen_rect()
        ->bottom_center_rect()
        ->grow(40, 150, 40, 150)
        ->offset(0, 100);

    bs := UI.default_button_settings();
    ts := UI.default_text_settings();

    bs.sprite = get_asset(Texture_Asset, "$AO/new/modal/buttons_2/button_2.png");
    bs.press_scaling = 0.35;

    result := UI.button(rect, bs, ts, "Click Me!");
    if result.clicked {
        log_info("Button was clicked!");
    }
}
Button sprite rules
You must use one of these sprites when drawing buttons:

"$AO/new/modal/buttons_2/button_1.png" (Orange)

"$AO/new/modal/buttons_2/button_2.png" (Green)

"$AO/new/modal/buttons_2/button_3.png" (Red)

"$AO/new/modal/buttons_2/button_5.png" (Blue)

"$AO/new/modal/buttons_2/button_7.png" (Pink)

"$AO/new/modal/buttons_2/button_8.png" (Grey)

"$AO/new/modal/buttons_2/button_9.png" (White)

UI state management
Use defer for every push/pop pair:


Copy
draw_layered_ui :: proc() {
    UI.push_screen_draw_context();
    defer UI.pop_draw_context();

    UI.push_layer(100);
    defer UI.pop_layer();

    UI.push_color_multiplier({1, 1, 1, 0.5});
    defer UI.pop_color_multiplier();

    // Draw UI here
}
IDs for repeated elements
When drawing lists or repeated items, push unique IDs:


Copy
draw_list :: proc(items: []Item) {
    rect := UI.get_safe_screen_rect()->inset(20);
    bs := UI.default_button_settings();
    ts := UI.default_text_settings();

    for i: 0..items.count-1 {
        UI.push_id("item_%", {i});
        defer UI.pop_id();

        item_rect := rect->cut_top(60);
        if UI.button(item_rect, bs, ts, items[i].name).clicked {
            select_item(i);
        }
    }
}
Common sizes
Some sizes that are known to look good across devices:

Text: Title 52, Body 36, World space text 0.30

Rects: Simple dialog 600x400, Standard button 210x74, Exit button 65x65

Best practices
Use defer for every push/pop pair.

Push IDs for repeated elements.

Use unscaled functions with computed dimensions.

Fit icon aspect ratios with rect->fit_aspect(texture->get_aspect()).

Always check is_local_or_server() before drawing interactive UI.