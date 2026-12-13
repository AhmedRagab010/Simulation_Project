# Restaurant Flow Lab

Live simulation: https://ahmedragab010.github.io/Simulation_Project/

This is a discrete-event simulation of restaurant dine-in, pickup, and delivery operations. Each run averages 1–100 independent shifts and reports average waits, service outcomes, and queue length. The full editable React source is in `Restaurant-Flow-Lab-React.zip`.

Features include kitchen and rider staffing, dining table capacity, ingredient inventory and stockout cancellations, customer abandonment after a configurable kitchen wait, scenario comparison, and CSV export.

The event timeline shows one representative shift from the batch. Orders without enough ingredients are cancelled; dine-in meals wait for a free table; customers leave when the configured wait limit is exceeded. This is a teaching simulation, not a forecast for a specific restaurant.
