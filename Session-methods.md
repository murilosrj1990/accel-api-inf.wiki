# How to use Session Methods

***

* **GET** http://{ACCEL_IP_ADDRESS}:3333/sessions

This method return all sessions in the BRAS.

Example:
`$ curl -X GET http://localhost:3333/sessions`


* **DELETE** http://{ACCEL_IP_ADDRESS}:3333/sessions

This method sends the parameters to end the session, and returns the command sent to end the sessions. The parameters is sent in JSON.

Example:
`$ curl -X DELETE -H "Content-Type: application/json" -d '{"terminate_type": "if", "terminate_parameter": "pppoe1", "terminate_mode": "hard"}' http://localhost:3333/sessions`

