# Utilización de TinyCMS

Basándonos en el principio KISS y utilizando comparaciones flexibles solo debemos hacemos 2 simples modificaciones:

Buscamos la linea $allowed y agregamos una sección:

```
$allowed = array('contacto',NULL);
```

Luego de agregar contacto deberemos crear la plantilla para dicha sección, esta deberá ser creada en la ruta: 

```
resources/templates/sources
```

Si estamos usando el ejemplo provisto, entonces podemos simplemente copiar el contenido del archivo index.tpl y siguiendo esa misma lógica completar la plantilla con nuestro contenido.

Luego para finalizar agregamos la nueva sección a nuestro selector:

```
switch($Path[0]){
      case 'contacto':
        $tpl->display('contacto.tpl'); 
      break; 
      default:
	$tpl->assign('title', 'Dealers Will Hear Car Talk at Noon.');
        $tpl->display('index.tpl');
      break;
}
```

Y con esto ya podremos visitar nuestra nueva sección. 