# Key enumeration

A key of the keyboard, a button or wheel direction of the mouse (MouseLeft to MouseWheelDown), or a button of a controller (ControllerA to ControllerRight). `D0` to `D9` are the digits above the letters, `NumPad0` to `NumPad9` the numeric keypad's, and the `Oem` keys are punctuation keys whose symbols depend on the keyboard's layout.

```csharp
public enum Key
```

## Values

| name | value | description |
| --- | --- | --- |
| None | `0` |  |
| Back | `8` |  |
| Tab | `9` |  |
| Enter | `13` |  |
| Pause | `19` |  |
| CapsLock | `20` |  |
| Kana | `21` |  |
| Kanji | `25` |  |
| Escape | `27` |  |
| ImeConvert | `28` |  |
| ImeNoConvert | `29` |  |
| Space | `32` |  |
| PageUp | `33` |  |
| PageDown | `34` |  |
| End | `35` |  |
| Home | `36` |  |
| Left | `37` |  |
| Up | `38` |  |
| Right | `39` |  |
| Down | `40` |  |
| Select | `41` |  |
| Print | `42` |  |
| Execute | `43` |  |
| PrintScreen | `44` |  |
| Insert | `45` |  |
| Delete | `46` |  |
| Help | `47` |  |
| D0 | `48` |  |
| D1 | `49` |  |
| D2 | `50` |  |
| D3 | `51` |  |
| D4 | `52` |  |
| D5 | `53` |  |
| D6 | `54` |  |
| D7 | `55` |  |
| D8 | `56` |  |
| D9 | `57` |  |
| A | `65` |  |
| B | `66` |  |
| C | `67` |  |
| D | `68` |  |
| E | `69` |  |
| F | `70` |  |
| G | `71` |  |
| H | `72` |  |
| I | `73` |  |
| J | `74` |  |
| K | `75` |  |
| L | `76` |  |
| M | `77` |  |
| N | `78` |  |
| O | `79` |  |
| P | `80` |  |
| Q | `81` |  |
| R | `82` |  |
| S | `83` |  |
| T | `84` |  |
| U | `85` |  |
| V | `86` |  |
| W | `87` |  |
| X | `88` |  |
| Y | `89` |  |
| Z | `90` |  |
| LeftWindows | `91` |  |
| RightWindows | `92` |  |
| Apps | `93` |  |
| Sleep | `95` |  |
| NumPad0 | `96` |  |
| NumPad1 | `97` |  |
| NumPad2 | `98` |  |
| NumPad3 | `99` |  |
| NumPad4 | `100` |  |
| NumPad5 | `101` |  |
| NumPad6 | `102` |  |
| NumPad7 | `103` |  |
| NumPad8 | `104` |  |
| NumPad9 | `105` |  |
| Multiply | `106` |  |
| Add | `107` |  |
| Separator | `108` |  |
| Subtract | `109` |  |
| Decimal | `110` |  |
| Divide | `111` |  |
| F1 | `112` |  |
| F2 | `113` |  |
| F3 | `114` |  |
| F4 | `115` |  |
| F5 | `116` |  |
| F6 | `117` |  |
| F7 | `118` |  |
| F8 | `119` |  |
| F9 | `120` |  |
| F10 | `121` |  |
| F11 | `122` |  |
| F12 | `123` |  |
| F13 | `124` |  |
| F14 | `125` |  |
| F15 | `126` |  |
| F16 | `127` |  |
| F17 | `128` |  |
| F18 | `129` |  |
| F19 | `130` |  |
| F20 | `131` |  |
| F21 | `132` |  |
| F22 | `133` |  |
| F23 | `134` |  |
| F24 | `135` |  |
| NumLock | `144` |  |
| Scroll | `145` |  |
| LeftShift | `160` |  |
| RightShift | `161` |  |
| LeftControl | `162` |  |
| RightControl | `163` |  |
| LeftAlt | `164` |  |
| RightAlt | `165` |  |
| BrowserBack | `166` |  |
| BrowserForward | `167` |  |
| BrowserRefresh | `168` |  |
| BrowserStop | `169` |  |
| BrowserSearch | `170` |  |
| BrowserFavorites | `171` |  |
| BrowserHome | `172` |  |
| VolumeMute | `173` |  |
| VolumeDown | `174` |  |
| VolumeUp | `175` |  |
| MediaNextTrack | `176` |  |
| MediaPreviousTrack | `177` |  |
| MediaStop | `178` |  |
| MediaPlayPause | `179` |  |
| LaunchMail | `180` |  |
| SelectMedia | `181` |  |
| LaunchApplication1 | `182` |  |
| LaunchApplication2 | `183` |  |
| OemSemicolon | `186` |  |
| OemPlus | `187` |  |
| OemComma | `188` |  |
| OemMinus | `189` |  |
| OemPeriod | `190` |  |
| OemQuestion | `191` |  |
| OemTilde | `192` |  |
| OemOpenBrackets | `219` |  |
| OemPipe | `220` |  |
| OemCloseBrackets | `221` |  |
| OemQuotes | `222` |  |
| Oem8 | `223` |  |
| OemBackslash | `226` |  |
| ProcessKey | `229` |  |
| OemCopy | `242` |  |
| OemAuto | `243` |  |
| OemEnlW | `244` |  |
| Attn | `246` |  |
| Crsel | `247` |  |
| Exsel | `248` |  |
| EraseEof | `249` |  |
| Play | `250` |  |
| Zoom | `251` |  |
| Pa1 | `253` |  |
| OemClear | `254` |  |
| MouseLeft | `193` | The mouse's left button. The mouse's buttons and wheel have key codes that no keyboard produces, so that a key option and [`IKeyboard`](./IKeyboard.md) take them as keys. |
| MouseRight | `194` | The mouse's right button. |
| MouseMiddle | `195` | The mouse's middle button, a press of the wheel. |
| MouseBack | `196` | The mouse's back side button, often called mouse 4. |
| MouseForward | `197` | The mouse's forward side button, often called mouse 5. |
| MouseWheelUp | `198` | The wheel turned away from the player: down for the frame it turns in, released at the next one. |
| MouseWheelDown | `199` | The wheel turned toward the player: down for the frame it turns in, released at the next one. |
| ControllerA | `200` | The A button of any connected controller. The controllers' buttons have key codes that no keyboard produces, so that a key option and [`IKeyboard`](./IKeyboard.md) take them as keys. |
| ControllerB | `201` | The B button of any connected controller. |
| ControllerX | `204` | The X button of any connected controller. |
| ControllerY | `205` | The Y button of any connected controller. |
| ControllerLeftShoulder | `206` | The left shoulder button of any connected controller. |
| ControllerRightShoulder | `207` | The right shoulder button of any connected controller. |
| ControllerLeftTrigger | `208` | The left trigger of any connected controller, pressed past its threshold. |
| ControllerRightTrigger | `209` | The right trigger of any connected controller, pressed past its threshold. |
| ControllerBack | `210` | The Back, View or Select button of any connected controller. |
| ControllerStart | `211` | The Start or Menu button of any connected controller. |
| ControllerLeftStick | `212` | A press of the left stick of any connected controller. |
| ControllerRightStick | `213` | A press of the right stick of any connected controller. |
| ControllerUp | `214` | Up on the D-pad of any connected controller. |
| ControllerDown | `215` | Down on the D-pad of any connected controller. |
| ControllerLeft | `216` | Left on the D-pad of any connected controller. |
| ControllerRight | `217` | Right on the D-pad of any connected controller. |

## See Also

* namespace [ModRunners.Api.Input](../ModRunners.Api.md)

<!-- DO NOT EDIT: generated by xmldocmd for ModRunners.Api.dll -->
