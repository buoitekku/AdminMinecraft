SHELL := /usr/bin/env bash

.PHONY: status health preflight start stop restart backup logs disk update-server update-plugins update-mods deploy-atmons

status:
	./scripts/mc-status

health:
	./scripts/mc-healthcheck

preflight:
	./scripts/mc-preflight

start:
	./scripts/mc-start

stop:
	./scripts/mc-stop

restart:
	./scripts/mc-restart

backup:
	./scripts/mc-backup

logs:
	./scripts/mc-tail-log

disk:
	./scripts/mc-disk-report

update-server:
	./scripts/mc-update-server

update-plugins:
	./scripts/mc-update-plugins

update-mods:
	./scripts/mc-update-mods

deploy-atmons:
	./scripts/mc-deploy-atmons
