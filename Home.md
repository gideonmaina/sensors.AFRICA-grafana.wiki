Welcome to the sensors.AFRICA-grafana wiki!

# First-time login

The default username and password fields are both `admin`. It is recommended you change the password when prompted. 
P.S The Grafana admin password environment `GF_SECURITY_ADMIN_PASSWORD` variable will not be respected and is a [Grafana GitHub issue].(https://github.com/grafana/grafana/issues/49055)

# Setting up the dashboard

1. Add a data source
In this case, the data source is PostgreSQL. Navigate to **Home > Connections > Add new connection** and type Postgres. 


It is advisable to create a read-only user for a connection 
