# method

---

## CaptureProtectionProvider

Platform: **`iOS v1.5.0⬆️`**, **`Android v1.5.0⬆️`**

Context Api Provider

recommend use top-level

### Using

```javascript
export default function App() {
  return (
    <CaptureProtectionProvider>
      <NavigationContainer> 
         {...}
      </NavigationContainer>
    </CaptureProtectionProvider>
  );
}

```

## useCaptureProtection

Platform: **`iOS v1.5.0⬆️`**, **`Android v1.5.0⬆️`**

custom hook with CaptureProtectionProvider

it return `isPrevent`, `status` as var, `bindProtection`, `releaseProtection` as function

`releaseProtection(rollback?:boolean)` return allow all capture event

`bindProtection()` return prevent all capture event

### Using

```javascript
  const { isPrevent, status, bindProtection, releaseProtection } = useCaptureProtection();

  React.useEffect(() => {
    bindProtection();
    return () => {
      releaseProtection(true);
    };
  }, []);

 ...

```
---

## addEventListener

Platform: **`iOS`**, **`Android v1.9.2⬆️`**

### Using

```javascript
CaptureProtection.addEventListener(({ status, isPrevent }) => {
  // do event
});
```

---

## setScreenRecordScreenWithText

Platform: **`iOS`**

setting `record protect screen` when draw `preventScreenRecord` and screen is recording

### Using

```javascript
CaptureProtection.setScreenRecordScreenWithText("WRITE_TEXT");
```

---

## setScreenRecordScreenWithImage

Platform: **`iOS`**

setting `record protect screen` when draw `preventScreenRecord` and screen is recording

### Using

```javascript
CaptureProtection.setScreenRecordScreenWithImage(require("image.png"));
```

---

## allowScreenshot

Platform: **`iOS`**, **`Android v1.1.0⬆️`**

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

Platform: **`iOS`**, **`Android v1.1.0⬆️`**

prevent screenshot event, if user take screenshot, screenshot image will show black screen

### Using

```javascript
await CaptureProtection.preventScreenshot();
```

---

## allowScreenRecord

Platform: **`iOS`**, **`Android v1.1.0⬆️`**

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

Platform: **`iOS`**, **`Android v1.1.0⬆️`**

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

Platform: **`iOS`**, **`Android v1.9.2⬆️`**

regist screenshot listener

### Using

```javascript
await CaptureProtection.addScreenshotListener();
```

---

## removeScreenshotListener

Platform: **`iOS`**, **`Android v1.9.2⬆️`**

remove screenshot listener

### Using

```javascript
await CaptureProtection.removeScreenshotListener();
```

---

## addScreenRecordListener

Platform: **`iOS`**

regist screen record listener

### Using

```javascript
await CaptureProtection.addScreenRecordListener();
```

---

## removeScreenRecordListener

Platform: **`iOS`**

remove screen record listener

### Using

```javascript
await CaptureProtection.removeScreenRecordListener();
```

---

## hasListener

Platform: **`iOS`**, **`Android v1.9.2⬆️`**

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

Platform: **`iOS`**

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

Platform: **`iOS`**, **`Android v1.1.0⬆️`**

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
