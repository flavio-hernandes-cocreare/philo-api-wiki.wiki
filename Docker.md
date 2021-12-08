This project runs **PhiloDocker**: https://github.com/paulo-cocreare/philo-docker

After installing **PhiloDocker** following the steps at the link above, you'll need to start the docker and run `composer install`, `migration` and `seeder`.

> Don't forget to configure the `.env` correctly!

## Starting PhiloDocker

```console
philo start
```

## Composer Install

```console
philo api console install
```

## Migration and Seeding

```console
philo api art migration:fresh --seed
```

The seeding on local environment will create the default data to start the dev.
