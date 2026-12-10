# Object schema

The Object Schema functionality gives you the opportunity to provide users with schematic representations of their objects. From a schematic representation, the relationships between the individual objects become clear (for example, the organisation of a PV system with system > inverter > string > module).
The schematic representation can also be placed on a background image.

## Enable / disable functionality
### Enable

Create the table `schemes` to manage the available schemas:

```sql
CREATE TABLE smartmonitoring.schemes (
	id bigserial NOT NULL,
	name varchar NOT NULL,
	CONSTRAINT schemes_pk PRIMARY KEY (id)
);
```

Create the table "schemes_visuals". This contains all visualisation options for the objects that are to be displayed.

```sql
CREATE TABLE smartmonitoring.schemes_visuals (
	id bigserial NOT NULL,
	schemes_id bigint NOT NULL,
	observedobject_id bigint NOT NULL,
	"name" varchar NULL,
	x int NOT NULL,
	y int NOT NULL,
	width int NULL,
	height int NULL,
	parent_id bigint NULL,
	image varchar NULL,
	fillcolor varchar NULL,
	bordercolor varchar NULL,
	"desc" varchar NULL,
	"type" varchar NULL,
	kind varchar NULL,
	linecalc varchar NULL,
	part1 bigint NULL,
	part2 bigint NULL,
	strokecolor varchar NULL,
	strokewidth int NULL,
	stroketension int NULL,
	CONSTRAINT schemes_visuals_pk PRIMARY KEY (id),
	CONSTRAINT schemes_visuals_fk FOREIGN KEY (schemes_id) REFERENCES smartmonitoring.schemes(id) ON DELETE CASCADE ON UPDATE CASCADE,
	CONSTRAINT schemes_visuals_fk_1 FOREIGN KEY (observedobject_id) REFERENCES smartmonitoring.tbl_observedobject(id) ON DELETE CASCADE ON UPDATE CASCADE,
	CONSTRAINT schemes_visuals_fk_2 FOREIGN KEY (parent_id) REFERENCES smartmonitoring.schemes_visuals(id) ON DELETE CASCADE ON UPDATE CASCADE,
	CONSTRAINT schemes_visuals_fk_3 FOREIGN KEY (part1) REFERENCES smartmonitoring.schemes_visuals(id) ON DELETE CASCADE ON UPDATE CASCADE,
	CONSTRAINT schemes_visuals_fk_4 FOREIGN KEY (part2) REFERENCES smartmonitoring.schemes_visuals(id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

Open the `tbl_navigationroute` table and add the following entry:
> What happens next?

### Disable

Open the `tbl_navigationroute` table and deactivate the entry "".
> What happens next?