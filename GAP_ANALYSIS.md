# swift-realtime-openai Gap Analysis

**Date:** 2025-12-09  
**Compared against:** OpenAI Realtime API (GA - December 2025)

---

## Summary

| Category | Issues Found | Priority | Action |
|----------|-------------|----------|--------|
| Event Handling | 1 | **Critical** | Fix now |
| Decoding Issues | 1 | **High** | Fix now |
| Input Transcription | 1 | Medium | Known issue - skip |
| Image Input | 1 | Medium | Future - skip for now |
| Missing Server Events | 1 | Low | Skip |

### What We Need for SuperChef (MVP)
- ✅ Voice input/output (working)
- ✅ Text input/output (working)  
- ❌ Messages appearing in UI → **FIX: conversationItemAdded**
- ❌ Decode crash → **FIX: outputAudioBufferCleared**

### Known Issues (Skip for Now)
- Input transcription (user speech → text) - library bug, workaround exists
- Image input - future feature, not MVP

---

## 1. Event Handling Issues (Critical)

### Issue 1.1: `conversationItemAdded` not handled in Conversation.swift

**File:** `Sources/UI/Conversation.swift`  
**Line:** ~170 (handleEvent switch)

**Problem:** The library defines `conversationItemAdded` in `ServerEvent.swift` but doesn't handle it in `Conversation.handleEvent()`. Only `conversationItemCreated` is handled.

**Impact:** Messages don't appear in `conversation.messages` array - **this is the bug we experienced!**

**Fix:**
```swift
// In handleEvent(), add case:
case let .conversationItemAdded(_, item, previousItemId):
    if let previousItemId, let index = entries.firstIndex(where: { $0.id == previousItemId }) {
        entries.insert(item, at: index + 1)
    } else {
        entries.append(item)
    }
```

### Issue 1.2: `conversationItemInputAudioTranscriptionDelta` not handled

**File:** `Sources/UI/Conversation.swift`

**Problem:** Library decodes this event but doesn't update the transcript incrementally.

**Impact:** User speech transcripts don't stream in real-time (only final result).

**Fix:**
```swift
case let .conversationItemInputAudioTranscriptionDelta(_, itemId, contentIndex, delta, _):
    updateEvent(id: itemId) { message in
        guard case let .inputAudio(audio) = message.content[contentIndex] else { return }
        message.content[contentIndex] = .inputAudio(
            .init(audio: audio.audio, transcript: (audio.transcript ?? "") + delta)
        )
    }
```

---

## 2. Decoding Issues (High)

### Issue 2.1: `Response.Usage` crashes on missing fields

**File:** `Sources/Core/Models/Response.swift`  
**Lines:** 64-82

**Problem:** API sometimes doesn't include all token detail fields, but library requires them.

**Current:**
```swift
public struct InputTokenDetails: Equatable, Hashable, Codable, Sendable {
    public let textTokens: Int
    public let audioTokens: Int
    public let cachedTokens: Int                    // ❌ Not always present
    public let cachedTokensDetails: CachedTokensDetails  // ❌ Not always present
}
```

**Fix:** Make optional with defaults:
```swift
public struct InputTokenDetails: Equatable, Hashable, Codable, Sendable {
    public let textTokens: Int
    public let audioTokens: Int
    public let cachedTokens: Int?
    public let cachedTokensDetails: CachedTokensDetails?
    
    // Add imageTokens from API docs
    public let imageTokens: Int?
}
```

### Issue 2.2: `output_audio_buffer.cleared` event not defined

**File:** `Sources/Core/Models/ServerEvent.swift`

**Problem:** API sends this event (WebRTC/SIP) but library doesn't have a case for it.

**Error seen:** `Failed to decode server event: {"type":"output_audio_buffer.cleared"...}`

**Fix:** Add to ServerEvent enum:
```swift
@CodedAs("output_audio_buffer.cleared")
case outputAudioBufferCleared(eventId: String, responseId: String)
```

---

## 3. Missing Content Types (Medium)

### Issue 3.1: No `input_image` content type

**File:** `Sources/Core/Models/Item.swift`  
**Lines:** 37-49 (`Item.Message.Content` enum)

**Problem:** The `gpt-realtime` model supports image inputs, but library doesn't have this content type.

**Current:**
```swift
public enum Content: Equatable, Hashable, Sendable {
    case text(String)
    case audio(Audio)
    case inputText(String)
    case inputAudio(Audio)
    // ❌ Missing: inputImage
}
```

**API supports:**
```json
{
    "type": "input_image",
    "image_url": "data:image/jpeg;base64,..."
}
```

**Fix:**
```swift
public struct Image: Equatable, Hashable, Codable, Sendable {
    public var url: String  // base64 data URL or https URL
    public var detail: String?  // "auto", "low", "high"
}

public enum Content: ... {
    // existing cases...
    case inputImage(Image)
}
```

### Issue 3.2: No `output_text` content type handling

**File:** `Sources/Core/Models/Item.swift`

**Problem:** API can return `output_text` type but library only handles `text`.

**Fix:** Add to decoder:
```swift
case "output_text":
    let container = try decoder.container(keyedBy: Text.CodingKeys.self)
    self = try .text(container.decode(String.self, forKey: .text))
```

---

## 4. Missing Server Events (Low Priority)

### Issue 4.1: DTMF event not defined

**File:** `Sources/Core/Models/ServerEvent.swift`

**Event:** `input_audio_buffer.dtmf_event_received` (SIP only)

**Impact:** Only affects telephony use cases.

---

## Recommended Fix Order

### ✅ Fix Now (2 changes)

1. **Add `conversationItemAdded` handling** → fixes empty messages
   - File: `Sources/UI/Conversation.swift`
   
2. **Add `outputAudioBufferCleared` event** → fixes decode crash
   - File: `Sources/Core/Models/ServerEvent.swift`

### ⏸️ Skip for Now (Known Issues)

- Input transcription delta/completed - complex, has workaround (disable transcription)
- Image input - future feature
- DTMF event - telephony only

---

## Files to Modify (MVP)

| File | Change |
|------|--------|
| `Sources/UI/Conversation.swift` | Add `conversationItemAdded` case |
| `Sources/Core/Models/ServerEvent.swift` | Add `outputAudioBufferCleared` case |
