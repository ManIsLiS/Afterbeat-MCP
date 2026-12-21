# Воспроизведение двух проверок скриптов

[Выводы и границы опыта](SCRIPTING.md). Нужны Cargo, Rust и компиляторы C/C++ для сборки встроенных Lua и Luau. В отдельной пустой папке создайте каталог `src` и сохраните блоки в файлы с указанными именами. Это тест для фиксированных примеров. Запускать через него сторонние команды небезопасно.

```sh
cargo generate-lockfile
cargo update -p rhai_codegen --precise 3.1.0
cargo run --locked --features lua54
cargo run --locked --features luau
cargo run --locked --features rhai
```

Собирайте каждый вариант отдельно. Тест сверяет количество и значения точек и отсчётов. Максимальная ошибка должна быть меньше `1e-10`. Точный результат округления может зависеть от платформы.

## Cargo.toml

```toml
[package]
name = "afterbeat-eval"
version = "0.1.0"
edition = "2021"
[features]
lua54 = ["mlua/lua54","mlua/vendored"]
luau = ["mlua/luau"]
rhai = ["dep:rhai"]
[dependencies]
mlua = { version = "=0.11.4", optional = true }
rhai = { version = "=1.23.4", optional = true }
```

## src/main.rs

```rust
use std::f64::consts::{PI, TAU};
use std::sync::{Arc, Mutex};

fn main() {
    let points = Arc::new(Mutex::new(Vec::<(f64, f64)>::new()));
    let samples = Arc::new(Mutex::new(Vec::<(f64, f64, f64)>::new()));
    let ring = points.clone();
    let track = samples.clone();

    #[cfg(any(feature = "lua54", feature = "luau"))]
    {
        let vm = mlua::Lua::new();
        let point = vm.create_function(move |_, p: (f64, f64)| {
            ring.lock().unwrap().push(p);
            Ok(())
        }).unwrap();
        let sample = vm.create_function(move |_, p: (f64, f64, f64)| {
            track.lock().unwrap().push(p);
            Ok(())
        }).unwrap();
        vm.globals().set("point", point).unwrap();
        vm.globals().set("sample", sample).unwrap();

        #[cfg(feature = "luau")]
        {
            vm.sandbox(true).unwrap();
            vm.load(include_str!("../ring.luau")).exec().unwrap();
            vm.load(include_str!("../effects.luau")).exec().unwrap();
        }
        #[cfg(feature = "lua54")]
        {
            vm.load(include_str!("../ring.lua")).exec().unwrap();
            vm.load(include_str!("../effects.lua")).exec().unwrap();
        }
    }
    #[cfg(feature = "rhai")]
    {
        let mut engine = rhai::Engine::new();
        engine.set_max_operations(100_000);
        engine.register_fn("point", move |x: f64, y: f64| {
            ring.lock().unwrap().push((x, y));
        });
        engine.register_fn("sample", move |s: f64, a: f64, x: f64| {
            track.lock().unwrap().push((s, a, x));
        });
        engine.run(include_str!("../ring.rhai")).unwrap();
        engine.run(include_str!("../effects.rhai")).unwrap();
    }

    let points = points.lock().unwrap();
    assert_eq!(points.len(), 32);
    let mut max_err = 0.0_f64;
    for (i, (x, y)) in points.iter().copied().enumerate() {
        let a = TAU * i as f64 / 32.0;
        let err = (x - 12.0 * a.cos()).hypot(y - 12.0 * a.sin());
        assert!(err < 1e-10);
        max_err = max_err.max(err);
    }
    println!("{} points max_err={:e}", points.len(), max_err);

    let samples = samples.lock().unwrap();
    assert_eq!(samples.len(), 321);
    let mut max_err = 0.0_f64;
    for (i, (s, a, x)) in samples.iter().copied().enumerate() {
        let p = |start: f64, len: f64| ((i as f64 - start) / len).clamp(0.0, 1.0);
        let scale = 1.0 + 0.2 * (PI * p(50.0, 200.0)).sin();
        let angle = 180.0 * p(80.0, 120.0);
        let q = p(160.0, 150.0);
        let shift = 0.5 * (1.0 - q) * (TAU * 4.0 * q).sin();
        for err in [(s - scale).abs(), (a - angle).abs(), (x - shift).abs()] {
            assert!(err < 1e-10);
            max_err = max_err.max(err);
        }
    }
    println!("{} samples max_err={:e}", samples.len(), max_err);
}
```

## ring.lua

```lua
local n, r = 32, 12
for i = 0, n - 1 do
    local a = 2 * math.pi * i / n
    point(r * math.cos(a), r * math.sin(a))
end
```

## ring.luau

```lua
local n: number = 32
local r: number = 12
for i = 0, n - 1 do
    local a = 2 * math.pi * i / n
    point(r * math.cos(a), r * math.sin(a))
end
```

## ring.rhai

```text
let n = 32;
let r = 12.0;
for i in 0..n {
    let a = 6.283185307179586 * i.to_float() / n.to_float();
    point(r * cos(a), r * sin(a));
}
```

## effects.lua

```lua
for ms = 0, 320 do
    local s, a, x = 1, 0, 0
    if ms >= 50 and ms <= 250 then
        s = 1 + 0.2 * math.sin(math.pi * (ms - 50) / 200)
    end
    a = 180 * math.min(1, math.max(0, (ms - 80) / 120))
    if ms >= 160 and ms <= 310 then
        local p = (ms - 160) / 150
        x = 0.5 * (1 - p) * math.sin(8 * math.pi * p)
    end
    sample(s, a, x)
end
```

## effects.luau

```lua
for ms = 0, 320 do
    local s, a, x = 1, 0, 0
    if ms >= 50 and ms <= 250 then
        s = 1 + 0.2 * math.sin(math.pi * (ms - 50) / 200)
    end
    a = 180 * math.min(1, math.max(0, (ms - 80) / 120))
    if ms >= 160 and ms <= 310 then
        local p: number = (ms - 160) / 150
        x = 0.5 * (1 - p) * math.sin(8 * math.pi * p)
    end
    sample(s, a, x)
end
```

## effects.rhai

```text
let pi = 3.141592653589793;
for ms in 0..321 {
    let t = ms.to_float();
    let s = 1.0;
    let x = 0.0;
    if ms >= 50 && ms <= 250 {
        s = 1.0 + 0.2 * sin(pi * (t - 50.0) / 200.0);
    }
    let a = 180.0 * min(1.0, max(0.0, (t - 80.0) / 120.0));
    if ms >= 160 && ms <= 310 {
        let p = (t - 160.0) / 150.0;
        x = 0.5 * (1.0 - p) * sin(8.0 * pi * p);
    }
    sample(s, a, x);
}
```
