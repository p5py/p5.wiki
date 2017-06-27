## Structure

- [x] `draw()`
- [x] `exit()`: Python builtin `exit()`
- [ ] `loop()`
- [ ] `noLoop()`
- [ ] `popStyle()`
- [ ] `pushStyle()`
- [ ] `redraw()`
- [x] `setup()`
- [ ] `thread()`

## Environment

- [ ] `cursor()`
- [ ] `delay()`
- [ ] `displayDensity()`
- [x] `focused`
- [x] `frameCount`
- [ ] `frameRate()`
- [ ] `frameRate`
- [ ] `fullScreen()`
- [x] `height`
- [ ] `noCursor()`
- [ ] `noSmooth()`
- [ ] `pixelDensity()`
- [ ] `pixelHeight`
- [ ] `pixelWidth`
- [ ] `settings()`
- [x] `size()`
- [ ] `smooth()`
- [x] `width`

## Data

### Conversion

 - [x] `binary()`: Python `bin()`
 - [x] `boolean()`: Python `bool()`
 - [x] `byte()`: There's `str.encode()` to convert a str to a byte string, but for other cases, do we really need a special `byte()` function?
 - [x] `char()`: Python `chr()`
 - [x] `float()`: Python `float()`
 - [x] `hex()`: Python `hex()`
 - [x] `int()`: Python `int()`
 - [x] `str()`: Python `str()`
 - [ ] `unbinary()`
 - [ ] `unhex()`

### String Functions

- [x] `join()`: Python builtin `str.join()`
- [ ] `match()`
- [ ] `matchAll()`
- [ ] `nf()`
- [ ] `nfc()`
- [ ] `nfp()`
- [ ] `nfs()`
- [ ] `split()`
- [ ] `splitTokens()`
- [ ] `trim()`

### Array Functions

- [x] `append()`: Python builtin `list.append()`
- [x] `arrayCopy()` Python standard library: `copy.copy()`, `copy.deepcopy()`
- [ ] `concat()`
- [ ] `expand()`
- [ ] `reverse()`
- [ ] `shorten()`
- [ ] `sort()`
- [ ] `splice()`
- [ ] `subset()`

## Shape

- [ ] `createShape()`
- [ ] `loadShape()`
- [ ] `PShape`

### 2D Primitives

- [ ] `arc()`
- [ ] `ellipse()`
- [x] `line()`
- [x] `point()`
- [x] `quad()`
- [x] `rect()`
- [x] `triangle()`

### Curves

- [ ] `bezier()`
- [ ] `bezierDetail()`
- [ ] `bezierPoint()`
- [ ] `bezierTangent()`
- [ ] `curve()`
- [ ] `curveDetail()`
- [ ] `curvePoint()`
- [ ] `curveTangent()`
- [ ] `curveTightness()`

### 3D Primitives

- [ ] `box()`
- [ ] `sphere()`
- [ ] `sphereDetail()`

### Attributes

- [ ] `ellipseMode()`
- [ ] `rectMode()`
- [ ] `strokeCap()`
- [ ] `strokeJoin()`
- [ ] `strokeWeight()`

### Vertex
- [ ] `beginContour()`
- [ ] `beginShape()`
- [ ] `bezierVertex()`
- [ ] `curveVertex()`
- [ ] `endContour()`
- [ ] `endShape()`
- [ ] `quadraticVertex()`
- [ ] `vertex()`

### Loading & Displaying
- [ ] `shape()`
- [ ] `shapeMode()`

## Input

### Mouse

- [ ] `mouseButton`
- [x] `mouseClicked()`
- [x] `mouseDragged()`
- [x] `mouseMoved()`
- [x] `mousePressed()`
- [x] `mousePressed`
- [x] `mouseReleased()`
- [x] `mouseWheel()`
- [x] `mouseX`
- [x] `mouseY`
- [x] `pmouseX`
- [x] `pmouseY`

### Keyboard

- [x] `key`
- [x] `keyCode`
- [x] `keyPressed()`
- [x] `keyPressed`
- [x] `keyReleased()`
- [x] `keyTyped()`


### Files

- [ ] `BufferedReader`
- [ ] `createInput()`
- [ ] `createReader()`
- [ ] `launch()`
- [ ] `loadBytes()`
- [ ] `loadJSONArray()`
- [ ] `loadJSONObject()`
- [ ] `loadStrings()`
- [ ] `loadTable()`
- [ ] `loadXML()`
- [ ] `parseJSONArray()`
- [ ] `parseJSONObject()`
- [ ] `parseXML()`
- [ ] `selectFolder()`
- [ ] `selectInput()`

### Time & Date

- [ ] `day()`
- [ ] `hour()`
- [ ] `millis()`
- [ ] `minute()`
- [ ] `month()`
- [ ] `second()`
- [ ] `year()`

## Output

### Text Area

- [x] `print()`
- [x] `printArray()`
- [x] `println()`

Python's default `print()` is powerful enough for all three of these :)

### Image

- [ ] `save()`
- [ ] `saveFrame()`

### Files

- [ ] `beginRaw()`
- [ ] `beginRecord()`
- [ ] `createOutput()`
- [ ] `createWriter()`
- [ ] `endRaw()`
- [ ] `endRecord()`
- [ ] `PrintWriter`
- [ ] `saveBytes()`
- [ ] `saveJSONArray()`
- [ ] `saveJSONObject()`
- [ ] `saveStream()`
- [ ] `saveStrings()`
- [ ] `saveTable()`
- [ ] `saveXML()`
- [ ] `selectOutput()`

## Transform

- [ ] `applyMatrix()`
- [ ] `printMatrix()`
- [ ] `resetMatrix()`
- [x] `popMatrix()`: not required.
- [x] `pushMatrix()`: `core.transforms.push_matrix()` this is a context manager and hence, requires no equivalent `popMatrix`
- [x] `rotate()`: `core.transforms.rotate()`
- [x] `rotateX()`: `core.transforms.rotate_x()`
- [x] `rotateY()`: `core.transforms.rotate_y()`
- [x] `rotateZ()`: `core.transforms.rotate_z()`
- [x] `scale()`: `core.transforms.scale()`
- [x] `shearX()`: `core.transforms.shear_x()`
- [x] `shearY()`: `core.transforms.shear_y()`
- [x] `translate()`: `core.transforms.translate()`

## Lights, Camera

### Lights

- [ ] `ambientLight()`
- [ ] `directionalLight()`
- [ ] `lightFalloff()`
- [ ] `lights()`
- [ ] `lightSpecular()`
- [ ] `noLights()`
- [ ] `normal()`
- [ ] `pointLight()`
- [ ] `spotLight()`

### Camera

- [ ] `beginCamera()`
- [ ] `camera()`
- [ ] `endCamera()`
- [ ] `frustum()`
- [ ] `ortho()`
- [ ] `perspective()`
- [ ] `printCamera()`
- [ ] `printProjection()`

### Coordinates

- [ ] `modelX()`
- [ ] `modelY()`
- [ ] `modelZ()`
- [ ] `screenX()`
- [ ] `screenY()`
- [ ] `screenZ()`

### Material Properties

- [ ] `ambient()`
- [ ] `emissive()`
- [ ] `shininess()`
- [ ] `specular()`

## Color

### Setting

- [x] `background()`
- [ ] `clear()`
- [ ] `colorMode()`
- [x] `fill()`
- [x] `noFill()`
- [x] `noStroke()`
- [x] `stroke()`

### Creating & Reading

- [ ] `alpha()`
- [ ] `blue()`
- [ ] `brightness()`
- [ ] `color()`
- [ ] `green()`
- [ ] `hue()`
- [ ] `lerpColor()`
- [ ] `red()`
- [ ] `saturation()`

## Image

- [ ] `createImage()`
- [ ] `PImage`

### Loading & Displaying

- [ ] `image()`
- [ ] `imageMode()`
- [ ] `loadImage()`
- [ ] `noTint()`
- [ ] `requestImage()`
- [ ] `tint()`

### Textures

- [ ] `texture()`
- [ ] `textureMode()`
- [ ] `textureWrap()`

### Pixels

- [ ] `blend()`
- [ ] `copy()`
- [ ] `filter()`
- [ ] `get()`
- [ ] `loadPixels()`
- [ ] `pixels[]`
- [ ] `set()`
- [ ] `updatePixels()`

## Rendering

- [ ] `blendMode()`
- [ ] `clip()`
- [ ] `createGraphics()`
- [ ] `noClip()`
- [ ] `PGraphics`

### Shaders

- [ ] `loadShader()`
- [ ] `PShader`
- [ ] `resetShader()`
- [ ] `shader()`

## Typography

- [ ] `PFont`

### Loading & Displaying

- [ ] `createFont()`
- [ ] `loadFont()`
- [ ] `text()`
- [ ] `textFont()`

### Attributes

- [ ] `textAlign()`
- [ ] `textLeading()`
- [ ] `textMode()`
- [ ] `textSize()`
- [ ] `textWidth()`

### Metrics

- [ ] `textAscent()`
- [ ] `textDescent()`

## Math

A lot of these are available inside the `math` standard library.

- [x] `PVector`: `pmath.vector.Vector`

### Calculation

- [x] `abs()`
- [x] `ceil()`
- [ ] `constrain()`
- [ ] `dist()`
- [ ] `exp()`
- [x] `floor()`
- [ ] `lerp()`
- [x] `log()`
- [ ] `mag()`
- [ ] `map()`
- [x] `max()`
- [x] `min()`
- [ ] `norm()`
- [x] `pow()`
- [x] `round()`
- [x] `sq()`
- [ ] `sqrt()`

### Trigonometry

- [x] `acos()`
- [x] `asin()`
- [x] `atan()`
- [x] `atan2()`
- [x] `cos()`
- [x] `degrees()`
- [x] `radians()`
- [x] `sin()`
- [x] `tan()`

### Random

- [ ] `noise()`
- [ ] `noiseDetail()`
- [ ] `noiseSeed()`
- [ ] `random()`
- [ ] `randomGaussian()`
- [ ] `randomSeed()`

## Constants

- [x] `HALF_PI`: `pmath.HALF_PI`
- [x] `PI`: `pmath.PI`
- [x] `QUARTER_PI`: `pmath.QUARTER_PI`
- [x] `TAU`: `pmath.TAU`
- [x] `TWO_PI`: `pmath.TWO_PI`
