# EditsCard

Consecutive file edits as one card: one bordered box, one `FileEditRow` per edit, split by hairlines. `TranscriptList` draws it for two or more edits in a row (a lone edit stays a row), unless the host draws items itself (`TranscriptActions.itemBuilder`).

```dart
import 'package:agent_kit/agent_kit.dart';
```

| Parameter | Type | Notes |
|---|---|---|
| `edits` | `List<FileEdit>` | Required. In order. |
| `actions` | `TranscriptActions` | Review diff, Undo, Open, `openEveryEdit` as on a single row. |
| `openLast` | `bool` | The last edit's diff starts open. The list sets it for the newest edit of the transcript. |

---

Generated from [`docs/components/transcript/EditsCard.md`](https://github.com/BubbleBuffer/agent-kit/blob/main/docs/components/transcript/EditsCard.md). Edit the file there; changes made on the wiki are overwritten.
