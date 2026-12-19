# Exponential Platform Layouts & Remote Media integration installation instructions

## Use Composer to install the integration

Run the following command to install Exponential Platform Layouts & Remote Media integration:

```
composer require netgen/layouts-remote-media
```

## Activate the bundle

Activate the bundle in your kernel class. Make sure it is activated after all
other Exponential Platform Layouts and Content Browser bundles:

```
...
...

$bundles[] = new Netgen\Bundle\LayoutsRemoteMediaBundle\NetgenLayoutsRemoteMediaBundle();

return $bundles;
```

## Configure the bundle

### Cache configuration

This bundle uses cache to store next cursor when fetching remote media, due to incompatibility between cursor-based pagination in Remote Media and limit/offset based pagination in Exponential Platform Layouts.

You can manually configure cache pool as well as desired TTL:


```yaml
netgen_layouts_remote_media:
    cache:
        pool: cache.app
        ttl: 7200
```

Above shown are the default used parameters. For more information about creating and configuring cache pools, see https://symfony.com/doc/current/cache.html.

### Root folder configuration

This integration also contains the integration for content browser, and the left tree is used to browse
through folders on the selected provider (eg. Cloudinary).

If you don't want to expose all folders available, this parameter allows you to configure the root folder,
so that you can see only folders that are below that one.

**NOTE:** this only limits the access to folders in the left tree, but it doesn't prevent you to access
resources outside of this configured folder - you can still find it via search.

```yaml
netgen_layouts_remote_media:
    root_folder: "images/layouts"
```

By default, this parameter is empty (null) so it will fetch all folders.

**IMPORTANT:** when using Cloudinary provider, content browser's folder tree is doing lots of heavy queries to
the API in the background. If you have lots of folders in the root, using this parameter might be
mandatory, to prevent timeouts or breaking API limits.

## Database

This bundle ships no migrations. Its table `nglayouts_remote_media_item` is created by the Doctrine migrations of `netgen/remote-media-bundle`, which also create the tables of Netgen Remote Media itself. They require MySQL or MariaDB.

All Netgen Remote Media packages share the migrations of `netgen/remote-media-bundle` and one version table, `ngrm_migration_versions`, because:

* one command updates the database of every installed package, instead of a separate command and version table for each package
* the table is always created after `ngrm_remote_resource_location` of Netgen Remote Media, which it references

Run the migrations of `netgen/remote-media-bundle`:

```
php bin/console doctrine:migrations:migrate --configuration=vendor/netgen/remote-media-bundle/migrations/doctrine.yaml
```

Run this command after every update of the bundles, for example as part of your deployment, so new migrations are applied. See the [Netgen Remote Media install instructions](https://github.com/netgen/NetgenRemoteMediaBundle/blob/3.0/docs/INSTALL.md#database) for running it automatically from the Composer scripts.
