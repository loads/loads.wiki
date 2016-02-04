# The Grand Vision

## Stabilize loads-broker

Fix any major errors as indicated in the backlog (Heka mount bug being the biggest one)

## Streamline the workflow

Right now anyone trying to use this newer version of the tools have to do a lot of manual work before even starting off . Some of the tools assume you have a lot of things installed already (specific version of Python, is `virtualenv` installed) and we need to make entry into using the tools easier.

It's proposed to have a single entry point for using "loads" be the loads/loads repo and then use a bootstrap Makefile to ensure we have all our prerequisites in place.

## Create a QUICKSTART guide

Right now people just "know" how to use the tool. A step-by-step guide is required, if only to identify pain points.

## Restart loads-web development

Currently there are two big things that need to be done

 * replace Persona auth w/ FxA auth - https://github.com/loads/loads-web/issues/87
 * Add ability to orchestrate a new run - https://github.com/loads/loads-web/issues/86
