[Back](https://github.com/NCATS-Tangerine/translator-knowledge-graph/wiki/Reference-Knowledge-Beacon-as-Prototype-TKG)

# Objective
We are cloning the "Reference Beacon" (a.k.a. mostly SemMedDb beacon) to leave the original reference beacon database intact.

# Chronology

* RKB (trla5.ncats.io) Neo4j database server cloned by NCATS (Trung) into a fresh NCATS cloud instance (trla7.ncats.io)
* *2018-Apr-11*: NGINX web server running on the new instance configured to run the Neo4j web client on URL http://tkg.ncats.io (note: contact project team for connection details)
* **TODO:** Figure out the configuration for HTTPS (port 443) proxy instead of HTTP (port 80).