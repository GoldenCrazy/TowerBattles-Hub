Getting Started with CSL
CSL is All Out's custom programming language built to make writing multiplayer games as easy as creating single player games.

CSL is All Out’s custom scripting language. It’s statically typed and feels most similar to Go/Odin — except gameplay state is automatically synced from the server to clients.

You don’t need to write RPCs, SyncVars, or custom replication. Focus on gameplay logic; the platform handles networking for you.

Your first script (main.csl)
When you create a new project, All Out generates a main.csl in your project’s scripts/ folder.


Copy
import "core:ao"

// ============================================================================
// Global lifecycle
// ============================================================================

ao_before_scene_load :: proc() {
    // Register item definitions, currencies, etc.
    // Runs before the scene is created.
}

ao_start :: proc() {
    // Called once when the scene starts.
}

ao_update :: proc(dt: float) {
    // Called every frame.
}

ao_late_update :: proc(dt: float) {
    // Called every frame after ao_update.
}

// ============================================================================
// Player lifecycle
// ============================================================================

Player :: class : Player_Base {
    ao_start :: method() {
    }

    ao_update :: method(dt: float) {
    }

    ao_late_update :: method(dt: float) {
    }

    ao_end :: method() {
    }
}
For example, log a message when each player joins:


Copy
Player :: class : Player_Base {
    ao_start :: method() {
        log_info("hello %", {this->get_username()});
    }
}
If you want a deeper explanation of when these functions run, see Game/Frame Lifecycle.

Imports
Your main.csl should import core:ao and any folders you create (like ui/, abilities/, etc).


Copy
import "core:ao"
import "ui"
In most projects, import in main.csl only. Don’t sprinkle imports across lots of files — you’ll eventually end up with confusing order/visibility issues.

Declarations (variables and constants)
Declarations bind a name to a value.

Variables

Copy
// General form
<name>: <type> = <expression>;
Either <type> or <expression> can be omitted:


Copy
// Explicit type
my_value: int = 42;

// Type inference
my_value := 42; // inferred to int

// Zero-init (same as my_value := 0;)
my_value: int;
Constants
Constants use :: and must be compile-time constants:


Copy
PI :: 3.14159265359;
MAX_PLAYERS :: 12;
This is invalid (because a is not compile-time constant):


Copy
a := 123;
b :: a; // compile error
Types
Primitive types
Signed integers: s8, s16, s32, s64

Unsigned integers: u8, u16, u32, u64

Booleans: b8, b16, b32, b64

Floats: f32, f64

Aliases:

int == s64

uint == u64

bool == b8

float == f32

Vectors: v2, v3, v4

string

typeid

any

Vector types
v2, v3, and v4 have .x, .y, .z, .w float fields:


Copy
pos: v2 = {10, 20};        // x=10, y=20
color: v4 = {1, 0, 0, 1};  // red with alpha=1
offset := v3{1, 4, 9};     // type inference
Structs and classes
Structs are value types (copies on assignment). Classes are reference types (you allocate them with new).

Structs (value types)

Copy
Food_Definition :: struct {
    name: string;
    food_value: int;
}

food: Food_Definition;
food.name = "Apple";
food.food_value = 10;
Classes (reference types)

Copy
Foo :: class {
    value: int;
    position: v2;
}

foo := new(Foo);
foo.value = 123;
foo.position = {12, 34};
Inheritance
Structs/classes can inherit from other structs/classes:


Copy
Animal :: class {
    name: string;
    age: int;
}

Dog :: class : Animal {
    breed: string;
}

dog := new(Dog);
dog.name = "Buddy";
dog.age = 5;
dog.breed = "Labrador";
Procedures and methods
Procedures (proc)

Copy
add :: proc(a: int, b: int) -> int {
    return a + b;
}

result := add(2, 4); // 6
Procedures are normal values and can be assigned/stored like any other value:


Copy
op := proc(a: int, b: int) -> int { return a + b; };
op = proc(a: int, b: int) -> int { return a * b; };
Methods (method)
Use method() inside a struct/class. Methods have an implicit this reference parameter.


Copy
Dog :: class {
    name: string;

    bark :: method() {
        log_info("% says bark!", {name});
    }
}

dog := new(Dog);
dog.name = "Buddy";
dog->bark();
Field access vs method calls
Use . for fields, -> for methods:


Copy
hp := player.health;        // field access
player->respawn();          // method call
entity->set_local_scale({2, 2});
Any procedure can be called as a “method” if its first parameter matches the receiver type. This is a common CSL pattern.

Arrays
CSL has a few “array-like” types you’ll use constantly:

Fixed arrays: [4]int

Slices / managed arrays: []T (often used as “read-only view” into an array)

Dynamic arrays: [..]T (resizable list)

Dynamic arrays expose .data, .count, and .capacity, and use method-call syntax for operations:


Copy
numbers: [..]int;
numbers->append(10);
numbers->append(20);

log_info("count: %", {numbers.count});
log_info("first: %", {numbers[0]});
For a full guide (including removal patterns), see Arrays and Collections.

Control flow
If / else

Copy
if hp <= 0 {
    die();
} else if hp < 25 {
    Notifier.notify(player, "Low health!");
} else {
    // all good
}
Switch

Copy
Item_Tier :: enum {
    COMMON;
    UNCOMMON;
    RARE;
    EPIC;
    LEGENDARY;
}

get_tier_color :: proc(tier: Item_Tier) -> v4 {
    switch tier {
        case .COMMON:    return {0.7, 0.7, 0.7, 1.0};
        case .UNCOMMON:  return {0.3, 0.8, 0.3, 1.0};
        case .RARE:      return {0.3, 0.5, 1.0, 1.0};
        case .EPIC:      return {0.7, 0.3, 0.9, 1.0};
        case .LEGENDARY: return {1.0, 0.8, 0.2, 1.0};
    }
    return {1, 1, 1, 1};
}
While / for / foreach

Copy
while condition {
    // ...
}

// Inclusive range: 0..9 includes 9
for i: 0..9 {
    log_info("i=%", {i});
}

// Iterate array/slice elements
for item: my_items {
    // ...
}

// Iterate custom iterators (common for entities/components)
foreach enemy: component_iterator(Enemy) {
    enemy->update_ai();
}
Casting
Use expr.(T) to cast:


Copy
a := 123.4;
b := a.(int);   // 123
c := b.(float); // 123.0
Passing by reference: ref (preferred)
When you need to modify a parameter, prefer ref over raw pointers.


Copy
update_position :: proc(pos: ref v2, velocity: v2, dt: float) {
    pos.x += velocity.x * dt;
    pos.y += velocity.y * dt;
}

my_pos := v2{0, 0};
update_position(ref my_pos, {10, 5}, 0.16);
Callbacks: function pointers + userdata (no closures)
CSL does not have closures. Inline proc(...) { ... } cannot capture surrounding variables.

To carry context, pair callbacks with a userdata: Object field:


Copy
Player :: class : Component {
    on_death_userdata: Object;
    on_death: proc(player: Player, userdata: Object);

    die :: method() {
        if on_death != null {
            on_death(this, on_death_userdata);
        }
    }
}

Death_Tracker :: class : Component {
    count: int;

    ao_start :: method() {
        player := entity->get_component(Player);
        player.on_death_userdata = this;
        player.on_death = proc(player: Player, userdata: Object) {
            tracker := userdata.(Death_Tracker);
            tracker.count += 1;
        };
    }
}
Type info (types as values)
typeid values can be passed to polymorphic procs:


Copy
default_of :: proc($T: typeid) -> T {
    t: T;
    return t;
}

a := default_of(int);      // 0
b := default_of(string);   // ""
c := default_of([4]int);   // {0, 0, 0, 0}
Best practices (CSL in All Out)
Avoid global gameplay state. Multiple players connect — store per-player state on Player instead.

Separate cosmetic vs gameplay logic. Use is_local() for local-only UI/particles, and is_local_or_server() for gameplay inputs that must run on server + local client.

Mobile-first defaults. Don’t rely on keyboard/mouse input unless your game is explicitly PC-focused.

If you’re unsure about syntax or APIs, check the api_reference/ folder generated in your project (it contains the latest core.csl surface).