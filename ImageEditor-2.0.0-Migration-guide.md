**(translating)**

There are a lot of changes for ImageEditor 2.0.0 including API changes and new features. This migration document will be nicely moving 2.0.0.

## Changed APIs
* New drawing mode change APIs
  * New APIs
    * `startDrawingMode(modeName)` starts a drawing mode
    * `stopDrawingMode()` stops current drawing mode and back to 'NORMAL' mode
    * `getDrawingMode()` returns current drawing mode name.
    * `getCropzoneRect()` returns cropping rect in 'CROPPER' drawing mode.
    * `crop(rect)` crops image given area

  * Removed APIs
    * `startCropping`, `endCropping`
    * `startDrawingShapeMode`, `endDrawingShapeMode`
    * `startFreeDrawing`, `endFreeDrawing`
    * `startLineDrawing`, `endLineDrawing`
    * `startTextMode`, `endTextMode`
    * `endAll`
    * `endCropping` is divided into three APIs
```js
var rect = imageEditor.getCropzoneRect();
imageEditor.crop(rect).then(() => {
    imageEditor.stopDrawingMode();
});
```

* Changed APIs
  * `removeActiveObject()` ==> `removeObject(id)`

* Support Promise API
  * All drawing APIs returns Promise and supports Undo/Redo.
  * List of related APIs
    * `addIcon`, `addImageObject`, `addShape`, `changeIconColor`, `changeShape`, `addText`, `changeText`, `changeTextStyle`, `resizeCanvasDimension`, `applyFilter`, `removeFilter`, `clearObjects`, `flipX`, `flipY`, `loadImageFromFile`, `loadImageFromURL`, `redo`, `undo`, `removeObject`, `resetFlip`, `rotate`, `setAngle`, `crop`, `setObjectPosition`, `setObjectProperties`

* Manipulating object properties
  * New APIs
    * `setObjectProperties` - Set properties(width, height, opacity)
    * `getObjectProperties` - Get properties(width, height, opacity)
    * `setObjectPosition` - Move object with origin(`{x:0, y: 0, originX: 'left', originY: 'top'}`)
    * `getObjectPosition` - Get object position according to origin
    * `getCanvasSize` - Get size of canvas(`{width: number, height: number}`)

* Use object is with all drawing APIs
  * 이전에는 사용자가 선택한 Object(== active object)를 대상으로 API를 사용할 수 있었다. 변경된 API에서는 Object Id를 전달 받아서 사용자 선택과 무관하게 Object를 편집할 수 있도록 변경되었다.
  * Object Id를 받는 방법은 Promise.then() 의 파라미터.id와 이벤트 콜백에서 파라미터.id를 사용한다.

* 그 외 기능 변경 및 버그 수정
  * 콜백함수 내에서 API를 호출할 수 없는 문제
  * 

## 이벤트 변경 내역
| As-Is | To-Be | 변경 | 이유 |
| ----- | ----- | --- | --- |
| **~~_activateText_~~** | **addText** | 이름 변경 | 'TEXT' 모드에서 mousedown이 왔을 경우 발생<br>보통 이벤트를 받아 `addText()`를 사용한다. |
| **_~~addObject~~_** | N/A | 제거 | 오브젝트가 추가된 경우인데, 필요성이 없어 제거됨 |
| **_~~adjustObject~~_** | **objectMoved**<br>**objectScaled** | 이름 및 기능 변경 | 오브젝트가 이동하거나 스케일값이 변경된 경우 발생 |
| ~~applyFilter~~ | N/A | 제거 | `applyFilter()` API의 Promise.then()으로 대체 |
| ~~clearImage~~ | N/A | 제거 | `loadImageFromFile()`, `loadImageFromURL()` API의 Promise.then()으로 대체 |
| ~~clearObjects~~ | N/A | 제거 | `clearObjects()` API의 Promise.then()으로 대체 |
| **_~~editText~~_** | **textEditing** | 이름 변경 | 텍스트 입력이 활성화된 경우 발생 |
| **~~_emptyRedoStack_~~** | **redoStackChanged** | 이름 및 기능 변경 | redoStack의 갯수가 변경될 때 스택 갯수를 전달한다. |
| **~~_emptyUndoStack_~~** | **undoStackChanged** | 이름 및 기능 변경 | undoStack의 갯수가 변경될 때 스택 갯수를 전달한다. |
| ~~endCropping~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |
| ~~endFreeDrawing~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |
| ~~endLineDrawing~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |
| ~~flipImage~~ | N/A | 제거 | `flipX()`, `flipY()` API의 Promise.then()으로 대체 |
| ~~loadImage~~ | N/A | 제거 | `loadImageFromFile()`, `loadImageFromURL()` API의 Promise.then()으로 대체 |
| **mousedown** | **mousedown** | 유지 |  |
| **_~~pushRedoStack~~_** | **redoStackChanged** | 이름 및 기능 변경 | redoStack의 갯수가 변경될 때 스택 갯수를 전달한다. |
| **_~~pushUndoStack~~_** | **undoStackChanged** | 이름 및 기능 변경 | undoStack의 갯수가 변경될 때 스택 갯수를 전달한다. |
| ~~removeObject~~ | N/A | 제거 | `removeObject()`API의 Promise.then()으로 대체 |
| ~~rotateImage~~ | N/A | 제거 | `rotate()`, `setAngle()` API의 Promise.then()으로 대체 |
| **_~~selectObject~~_** | **objectActivated** | 이름 및 기능 변경 | 오브젝트가 선택된 경우, `activateText`에서 주던 텍스트 파라미터를<br>여기에서 전달한다.ex> params.text, params.fontSize |
| ~~startCropping~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |
| ~~startFreeDrawing~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |
| ~~startLineDrawing~~ | N/A | 제거 | 상태 모드 변경은 이벤트 필요 없음. |

## 해결된 이슈
* [Remove object shape tool](https://github.com/nhnent/tui.component.image-editor/issues/16)