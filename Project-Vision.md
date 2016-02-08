# The Grand Vision

## Stabilize loads-broker

Fix any major errors as indicated in the backlog (Heka mount bug being the biggest one)

## Streamline the workflow

Right now anyone trying to use this newer version of the tools has to do a lot of manual work before even starting off.  Some of the tools assume you have a lot of things installed already (a specific version of Python, `virtualenv`, etc.) and we need to make starting to use the tools easier.

It's been proposed to have the single entry point for using "loads" be the loads/loads repo and then use a bootstrap Makefile to ensure we have all our prerequisites in place.

## Create a QUICKSTART guide

Right now people just "know" how to use the tool. A step-by-step guide is required, if only to identify pain points.

## Restart loads-web development

Currently there are two big things that need to be done:

* Replace Persona auth w/ FxA auth - https://github.com/loads/loads-web/issues/87
* Add the ability to orchestrate a new run - https://github.com/loads/loads-web/issues/86
