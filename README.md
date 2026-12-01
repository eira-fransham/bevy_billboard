# bevy_billboard

Billboard text and texture support for Bevy, forked from the abandoned
[`bevy_mod_billboard`](https://github.com/slyedoc/bevy_mod_billboard) but updated
with bugfixes and Bevy 0.20 compatibility.

![showcase](images/showcase.png)

## Bevy Compatibility

| Bevy Version | Crate Version |
| ------------ | ------------- |
| `0.20`       | `0.1.0`       |

## Example

Setup:

```rs
use bevy_billboard::prelude::*;

App::new()
    .add_plugins((DefaultPlugins, BillboardPlugin));
```

Text:

```rs
commands
    .spawn((
        BillboardText::default(),
        TextLayout::justify(Justify::Center),
        Transform::from_scale(Vec3::splat(0.0085)),
    ))
    .with_child((
        TextSpan::new("IMPORTANT"),
        TextFont::from(fira_sans_regular_handle.clone()).with_font_size(60.0),
        TextColor::from(Color::Srgba(palettes::css::ORANGE)),
    ))
    .with_child((
        TextSpan::new(" text"),
        TextFont::from(fira_sans_regular_handle.clone()).with_font_size(60.0),
        TextColor::from(Color::WHITE),
    ));
```

Texture:

```rs
commands.spawn((
    BillboardTexture(image_handle.clone()),
    BillboardMesh(meshes.add(Rectangle::from_size(Vec2::splat(2.0)))),
    Transform::from_xyz(0.0, 5.0, 0.0),
));
```

Full examples at [examples](examples).

## License

Licensed under either of

- Apache License, Version 2.0
  ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license
  ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.
