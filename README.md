# Steam

The rendering stack used by both Wagon and Engine. It includes:

- the rack stack to pages and already precompiled assets (through webpack, vite or other).
- the liquid drops/filters/tags libs to parse and render liquid templates.
- a Filesystem adapter which reads the source of a site written for Wagon.
- a MongoDB adapter which reads an existing site hosted by the Locomotive Engine.

**Note:** Steam passes all the specifications of both Wagon and Engine.

## Installation [WIP]

```bash
gem install puma
gem install locomotivecms_steam
```

## Usage

### Command line:

*Warning*: For now, Steam is not aimed to be run standalone. The following is just a proof of concept.

Display all the options:

```bash
steam --help
```

Render a local Wagon site:

```bash
steam --path=<PATH to a Wagon site>
```

Render a Engine site:

```bash
steam --database=<NAME of the MongoDB database used by the Engine> --assets-path=<PATH to the public folder of the Locomotive>
```

Once launched, open your browser

```bash
open localhost:8080
```

### Inside Engine / Wagon:

[https://github.com/locomotivecms/engine/blob/master/lib/locomotive/steam_adaptor.rb](https://github.com/locomotivecms/engine/blob/master/lib/locomotive/steam_adaptor.rb)
[https://github.com/locomotivecms/engine/blob/master/spec/dummy/config/routes.rb](https://github.com/locomotivecms/engine/blob/master/spec/dummy/config/routes.rb#L12)

[https://github.com/locomotivecms/wagon/blob/master/lib/locomotive/wagon/commands/serve_command.rb](https://github.com/locomotivecms/wagon/blob/master/lib/locomotive/wagon/commands/serve_command.rb#L65)
[https://github.com/locomotivecms/wagon/blob/master/lib/locomotive/wagon/commands/serve_command.rb](https://github.com/locomotivecms/wagon/blob/master/lib/locomotive/wagon/commands/serve_command.rb#L138)

## TODO

see the list in the issues section.

## Contributing

1. Fork it ( http://github.com/<my-github-username>/locomotivecms/steam )
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create new Pull Request

## Running the tests

Some specs need MongoDB. The Docker configuration of this repository runs the same version as the CI, on port 27018.

The MongoDB database tools (`mongorestore`, `mongostat`) are required on your machine. On macOS:

```bash
brew tap mongodb/brew
brew install mongodb-database-tools
```

Start MongoDB:

```bash
docker compose up -d --wait
```

Init the database with demo data:

```bash
MONGO_HOST=127.0.0.1:27018 bundle exec rake mongodb:test:seed
```

Run all the tests:

```bash
MONGO_HOST=127.0.0.1:27018 bundle exec rspec
```

Without `MONGO_HOST`, the specs use `127.0.0.1:27017`.

## License

Copyright (c) 2010-2024 NoCoffee. MIT Licensed, see MIT-LICENSE for details.
