> Version v2.0.0-rc.1

[![Build Status](https://travis-ci.org/dolejska-daniel/riot-api.svg?branch=master)](https://travis-ci.org/dolejska-daniel/riot-api)
[![Test Coverage](https://api.codeclimate.com/v1/badges/a88fdd1c70550da21538/test_coverage)](https://codeclimate.com/github/dolejska-daniel/riot-api/test_coverage)
[![GitHub release](https://img.shields.io/github/release/dolejska-daniel/riot-api.svg)](https://github.com/dolejska-daniel/riot-api)
[![GitHub pre release](https://img.shields.io/github/release/dolejska-daniel/riot-api/all.svg?label=pre%20release)](https://github.com/dolejska-daniel/riot-api)
[![Packagist](https://img.shields.io/packagist/v/dolejska-daniel/riot-api.svg)](https://packagist.org/packages/dolejska-daniel/riot-api)
[![Packagist](https://img.shields.io/packagist/l/dolejska-daniel/riot-api.svg)](https://packagist.org/packages/dolejska-daniel/riot-api)

## Introduction

Welcome to Wiki for this repo!

The goal of this library is to create easy-to-use
library for anyone who might need one. This is fully object oriented API wrapper for
League of Legends' API. A small DataDragon API is also included.

Here are some handy features:

- **[[Rate limit caching|LeagueAPI: Rate limiting]]** and limit exceeding prevention - fully automatic.
- **[[Call caching|LeagueAPI: Call caching]]** - this enables the library to re-use already fetched data within short
timespan - saving time and API rate limit.
- **[[StaticData linking|LeagueAPI: StaticData linking]]** - library can automatically link Static Data related to your
request right into the returned object.
- **[[Custom callbacks|LeagueAPI: Callback functions]]** - you can set custom function which will be called before
or after the request is processed.
- **[[Object extensions|LeagueAPI: Extensions]]** - you can implement own methods to the fetched API objects itself
and enable yourself to use them later to ease of your work.
- **Interim mode** support, you are going to be able to use the API the same way
 whether your key is in `interim mode` or not (meaning you won't need to change anything
 when you jump to production).
- **[[CLI supported|LeagueAPI: CLI support]]**! You can use the library easily even in PHP CLI mode.
- **Objects everywhere**! API calls return data in special objects.

I would be grateful for any feedback - so if you can give me any, just do it! Also feel free
to send pull requests if you find anything that is worth improving!

Please, read on :)

## Downloading

The easiest way to get this library is to use [Composer](https://getcomposer.org/). While
having Composer installed it takes only `composer require dolejska-daniel/riot-api` to
get the library ready!

If you are not fan of Composer, you can download [whole repository in .zip archive](https://github.com/dolejska-daniel/riot-api/archive/master.zip)
or clone the repository using Git - `git clone https://github.com/dolejska-daniel/riot-api`.
_But in this case, you will have to create your own autoload function._