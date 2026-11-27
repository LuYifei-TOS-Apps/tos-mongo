# MongoDB Community for TOS 7

This package runs MongoDB Community 7.0.48 from the official Docker image. MongoDB requires a suitable x86_64 processor with AVX or an ARMv8.2-A or newer arm64 processor. Check the NAS CPU against the upstream requirements before installing. [MongoDB platform requirements](https://www.mongodb.com/docs/v7.0/administration/production-notes/)

1. Install the matching package and start it in App Center. The database listens on port `19217`.
2. Open a Docker Manager terminal for the `mongo` service and read the generated administrator password from `/var/lib/tos-mongo/credentials/admin-password`.
3. Connect with `mongosh --host <NAS-IP> --port 19217 --username tosadmin --authenticationDatabase admin`. Create a separate database user with the permissions your application needs. Use a private LAN or configure MongoDB TLS before serving untrusted networks.

The database files and generated password are persisted in `database/` and `credentials/` under the mounted app data directory. Initialization and MongoDB run as UID/GID `999:999`, which needs write access to that directory. Use `mongodump` or a stopped filesystem backup to preserve the data. Save any needed copies before uninstalling and use the App Center data deletion option when you intend to erase the local instance.

[Privacy policy](PRIVACY.md) · [MongoDB 7.0 documentation](https://www.mongodb.com/docs/v7.0/) · [Community Server source and license](https://github.com/mongodb/mongo)
