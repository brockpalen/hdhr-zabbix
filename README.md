# Zabbix Template for Silicondust HD HomeRun

This is a simple template for monitoring HD HomeRun network tuners. This was my first template and was tested against a 4k flex. 
Assuming others support the `status.json` and `discover.json` it should work.

## Macros

{$HDHR.BUSY.TIME} : Time before alerting when all discovered tuners are busy. 
{$HDHR.SIGNAL.LOW}: Single precent below which to alert

## Setup

The template uses {HOST.CONN} so will use the IP the host interface is created with.
It does use the ICMP Ping template so you must add an interface for the host.
