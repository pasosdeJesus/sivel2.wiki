Las novedades pueden verse en <https://github.com/pasosdeJesus/sivel2/releases/tag/v2.0b11>

* Para facilitar personalizaciones a los menús, ahora `app/views/layout/application.html.erb` no se distribuye, sino `app/views/layout/application.html.erb.plantilla`, así que debe ejecutar:
```sh
cp app/views/layouts/application.html.erb.plantilla app/views/layouts/application.html.erb
```

* Se ha activado la ayuda visual de formularios, para que opere asegurese de modificar `config/routes.rb` de forma que al final del `scope` incluya algo como lo siguiente (cambiando `"/sivel2"` por el punto de montaje de su SIVeL):
```rb
  mount Sip::Engine => "/sivel2", as: 'sip'
  mount Mr519Gen::Engine => "/sivel2", as: 'mr519_gen'
  mount Heb412Gen::Engine => "/sivel2", as: 'heb412_gen'
  mount Sivel2Gen::Engine => "/sivel2", as: 'sivel2_gen'
```
