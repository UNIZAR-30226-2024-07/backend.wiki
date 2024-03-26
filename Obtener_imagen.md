Para obtener una imagen de la base de datos, se debe poner la siguiente dirección en el source de la imagen:

``` js
<img src={https://backend-uf65.onrender.com/images/GoogleMaps.png/>
```

Es un ejemplo de React. Se recomienda trabajar de manera ordenada. En WEB se tiene el siguiente contenido:

``` js
<img src={constants.dirApi + "/" + constants.uploadsFolder + "/" + avatarData.imageFileName}/>

// En el fichero constants:
// Constantes 
const constants = {
    // Raiz del proyecto
    root: '/Frontend_Web/',

    // Api
    dirApi: 'https://backend-uf65.onrender.com',

    // uploadsFolder
    uploadsFolder: 'images'
}

export default constants;
```

- Notese que `GoogleMaps.png` se refiere a `avatarData.imageFileName`, siendo avatarData toda la información de un avatar.
