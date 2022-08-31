`docker run -d --hostname my-rabbit --name some-rabbit -p 15672:15672 -p 1883:1883 rabbitmq:3-management`

To enable RabbitMQ MQTT execute `rabbitmq-plugins enable rabbitmq_mqtt` in container's console


Pre-configurated image ` docker run -d --name rabbit-home -p 15672:15672 -p 1883:1883 lkiran/rabbit-home`