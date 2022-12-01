# Three.js

Ik begon mijn project met een 3d tafel die ik gemaakt had van puur css. Ik was hier niet tevreden mee en begon te zoeken naar een alternatief. Kennelijk was het mogelijk om via three.js 3D objecten in te laden. Dit klonk erg ingewikkeld en ik begon online documentaties te lezen. Vooral [deze](https://threejs.org/docs/) website heeft mij hiermee veel geholpen. De uitleg was best duidelijk, maar ik liep nog steeds tegen dingen aan.

Ik kreeg het wel voor elkaar om een object in te laden. Dit deed ik namelijk met GLTF loader. Op onderstaande wijze:
 

Canvas
<br>
`const canvas = document.querySelector('canvas.webgl')`

Sizes
<br>
`const sizes = {
    width: 800,
    height: 600
}`

Scene
<br>
`const scene = new THREE.Scene()`

Object
<br>
`const cubeGeometry = new THREE.BoxGeometry(1, 1, 1)
const cubeMaterial = new THREE.MeshBasicMaterial({
    color: '#ff0000'
})
const cubeMesh = new THREE.Mesh(cubeGeometry, cubeMaterial)
scene.add(cubeMesh)`

Camera
<br>
`const camera = new THREE.PerspectiveCamera(75, sizes.width / sizes.height)
camera.position.z = 3
scene.add(camera)`

Renderer
<br>
`const renderer = new THREE.WebGLRenderer({
    canvas: canvas
})
renderer.setSize(sizes.width, sizes.height)
renderer.render(scene, camera)
`

In principe is dit hierboven de basis voor elke 3D ruimte die je wilt maken, maar natuurlijk kan dit veel makkelijker. Via de cursus van [Bruno Simon](https://threejs-journey.com/) ben ik enkele lessen gaan volgen en uiteindelijk heb ik via een combi van three.js en react een 3D ruimte gebouwd. Ik heb veel van deze cursus geleerd, maar ben nog lang niet klaar met alle video's kijken. De video's die ik tot nu toe gezien heb, heb ik namelijk ook in 1.75x gekeken, omdat het zoveel informatie was. 

Hieronder zie je de basis van mijn project met three.js en react. Zoals je ziet worden ze beide ingeladen in de index.js. Vervolgens word het canvas aangemaakt. Hiervoor noemde we dit nog de scene, maar dit is dus een makkelijkere versie! Ook hier laad je weer een camera in en heb ik een console log toegevoegd voor als je naast het object klikt.
<br>
<img width="1074" alt="image" src="https://user-images.githubusercontent.com/90195015/205162565-54bb8bea-cc06-49ec-a826-67bcd7496f98.png">

Dan komt nu het echte werk. Hier worden de object ingeladen in het canvas, maar ook de lichten. De objecten kunnen we stijlen door ze in <primitive> te stoppen, via hier heb ik bij sommige objecten ook een functie toegevoegd! 
<br>
![image](https://user-images.githubusercontent.com/90195015/205162468-05bb6c36-02c4-493e-a427-3b74b6bb09f3.png)

