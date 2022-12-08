# method

## addEventListener

### Using

```javascript
CaptureProtection.addEventListener(({ status, isPrevent }) => {
  // do event
});
```

---

## setScreenRecordScreenWithText

setting `record protect screen` when draw `preventScreenRecord` and screen is recording

### Using

```javascript
CaptureProtection.setScreenRecordScreenWithText("WRITE_TEXT");
```

---

## setScreenRecordScreenWithImage

setting `record protect screen` when draw `preventScreenRecord` and screen is recording

### Using

```javascript
CaptureProtection.setScreenRecordScreenWithImage(require("image.png"));
```

---

## allowScreenshot

disable prevent screenshot event, if use `true` parameter, remove take screenshot event

### Using

```javascript
// only allow screenshot
await CaptureProtection.allowScreenshot();
// allow screenshot and remove listener
await CaptureProtection.allowScreenshot(true);
```

---

## preventScreenshot

prevent screenshot event, if user take screenshot, screenshot image will show black screen

### Using

```javascript
await CaptureProtection.preventScreenshot();
```

---

## allowScreenRecord

disable prevent screen recording event, if use `true` parameter, remove take screen recording event

### Using

```javascript
// only allow screen recording
await CaptureProtection.allowScreenRecord();
// allow screen recording and remove listener
await CaptureProtection.allowScreenRecord(true);
```

---

## preventScreenRecord

prevent screen recording event, if user recording screen, screen change `record protect screen`

when prevent recording to already record, use `true` parameter

### Using

```javascript
// prevent screen record
await CaptureProtection.preventScreenRecord();
// prevent screen record, if user already record, change immediate
await CaptureProtection.preventScreenRecord(true);
```

---

## addScreenshotListener

regist screenshot listener

### Using

```javascript
await CaptureProtection.addScreenshotListener();
```

---

## removeScreenshotListener

remove screenshot listener

### Using

```javascript
await CaptureProtection.removeScreenshotListener();
```

---

## addScreenRecordListener

regist screen record listener

### Using

```javascript
await CaptureProtection.addScreenRecordListener();
```

---

## removeScreenRecordListener

remove screen record listener

### Using

```javascript
await CaptureProtection.removeScreenRecordListener();
```

---

## hasListener

return listener regist status

### Using

```javascript
const captureListener = await CaptureProtection.hasListener();

if (captureListener?.record) {
  // record listener is exist
}
if (captureListener?.screenshot) {
  // screenshot listener is exist
}
```

---

## isScreenRecording

return user recoding screen now

### Using

```javascript
const isScreenRecord = await CaptureProtection.isScreenRecording();

if (isScreenRecord) {
  // user already recoding
}
```

---

## getPreventStatus

return prevent event status

### Using

```javascript
const preventStatus = await CaptureProtection.getPreventStatus();

if (preventStatus?.record) {
  // screen record is prevent
}
if (preventStatus?.screenshot) {
  // screenshot is prevent
}
```
