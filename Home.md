# SymcronBundle

## Setup

composer.json

```json
"mrapps/symcronbundle": "@dev",
```

```json
 "repositories": [
     {
      "type": "vcs",
      "url": "https://github.com/MrAPPs-RSM/MrappsSymcronBundle.git"
     }
   ]
```

app/config/routing.yml

```yml
mrapps_symcron:
    resource: "@MrappsSymCronBundle/Controller"
    type:     annotation
    prefix:   /
```

app/AppKernel.php

```php
  $bundles = [
            new \Mrapps\SymCronBundle\MrappsSymCronBundle(),
        ];
```

