## Intro

As a part of my Master's thesis, I am currently acquiring sufficient knowledge for implementing additional network layers on Ariel OS. The goal is to eventually provide an asynchronous no_std variant of an MQTT client over TLS.
In order to document my onboarding process, I am writing this blog which will contain some details of every step on my journey. I hope this information will also prove useful for future Ariel newbies like me.

## Hardware

For testing I am using a [Nordic nRF52840dk](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-DK) development kit. This single-board computer comes with several peripherals like a 2.4 GHz antenna, multiple programmable LEDs, an on-board USB debugging probe by J-Link and more. Since Ariel OS fully supports it, this will be my main development hardware. I will be using this device, if not stated otherwise.

Additionally, I will also be using a [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#picow-technical-specification) as a secondary development unit when the need for it arises. To be able to program it, an external [Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) using the CMSIS-DAP standard will have to be connected accordingly.

## Example Program for LED Manipulation via Telnet

As my first programming task, I was instructed to write some code that is able to toggle an LED when receiving the command over TCP via telnet.

Luckily, there were already some fitting examples which I could use as a starting point:

1. "[tcp-echo](https://github.com/ariel-os/ariel-os/blob/0f60d0c61154ddc02035694f4690c9c956073ee7/examples/tcp-echo/src/main.rs)" - launches a TCP service that acts as a input-output loopback
2. "[blinky](https://github.com/ariel-os/ariel-os/blob/0f60d0c61154ddc02035694f4690c9c956073ee7/examples/blinky/src/main.rs)" - toggles the LED on and off according to a set duration

To combine the two functionalities, I first had to think of a simple, String-based protocol to switch the LED on and off. In this very straightforward case, sending a "1" to turn the light on and a "0" to turn it off seemed adequate enough. For every other input, the state of the LED should remain unchaged. 

The previously existing "tcp-echo" example already provides measures to read received TCP messages into a character buffer of 4kb. 

```rust
let mut buf = [0; 4096];
```

However, instead of agnostically sending back the received message contents in the buffer, it was then necessary to parse the input into a String and establish a control flow. 

```rust
let msg = match core::str::from_utf8(&buf[..n]) {
    Ok(it) => it.trim(),
    Err(_) => {
        info!("encoding error");
        break;
    }
};

...

match msg {
    "0" => {
        led.set_high();
        r = socket.write_all(b"LED turned off\r\n").await;
    }
    "1" => {
        led.set_low();
        r = socket.write_all(b"LED turned on\r\n").await;
    }
    _ => r = socket.write_all(&buf[..n]).await,
}
```

As can also be seen in the "blinky" example, Ariel OS already contains a functioning driver for the LED peripheral which can be used out of the box. Should the message contain any other String than "0" or "1", loopback still works by default.

In order for Laze to recognize the new program and complete the build successfully, the new "tcp-blinky" folder had yet to be added to the configuration in `examples/laze.yaml`. Building and flashing can then occur in a single step by executing `laze build -b nrf52840dk run`.

The final step before being able to interact with the program is fixing the network configuration. According to my experience this has to be done every time after flashing or reconnecting the device. Luckily, this procedure consists of just 3 commands:

```bash
$ sudo ip address add 10.42.0.1/24 dev <WIRED_NETWORK_INTERFACE>
$ sudo ip link set up dev <WIRED_NETWORK_INTERFACE>
$ sudo ip address show dev <WIRED_NETWORK_INTERFACE>
```

Afterwards, a connection can be established via `telnet 10.42.0.61 1234` during which the LED can be toggled by entering either a "0" or a "1".

The complete code is available here: https://github.com/marvellousmarvolo/ariel-os/tree/network-stack-lerning/examples/tcp-blinky

## LED Manipulation via Basic Protocol Between Two Nodes

Taking the aforementioned application one step further, I tried implementing a TCP-based client that would be able to trigger the LED state of a server which is running "tcp-blinky". The initial idea was to establish a TCP connection with the listener by pressing a button on one device, which would then toggle the LED state of the second device. Unfortunately, the Raspberry Pi Pico W which I used as my second Ariel OS device had neither an onboard button nor an accessible LED ([it was moved from GPIO to the CYW43 WiFi chip in the W version](https://github.com/rp-rs/rp-hal/issues/525)). It could therefore not serve as either sender or receiver in this setup.

> NOTE: When compiling for the Raspberry Pi Pico W, additional parameters have to be passed so that it does not default to establishing a WiFi connection, but instead uses a wired one:
>
>```bash
>$ laze build --builders rpi-pico-w --select usb-ethernet run
>```

As a workaround, I decided to trigger the LED with a time-based sender instead (for now). The program switches a boolean variable called "toggle" from true to false and vice versa in a loop and sends a "0" or a "1" respectively. To create some pause between the messages, the program is instructed to wait for one second at the end of each loop.

```rust
loop {
    let msg = match toggle {
        false => b"0",
        true => b"1",
    };

    match socket.write_all(msg).await {
        Ok(()) => {
            info!("sent: {}", msg);
        }
        Err(e) => {
            info!("write error: {:?}", e);
            break;
        }
    };

    toggle = !toggle;
    Timer::after(Duration::from_millis(1000)).await;
}
```

Special attention has to be paid to configuring the network sockets. In order to successfully connect to the "tcp-blinky" receiver, the static IP address has to be known beforehand and hardcoded like below.

```rust
info!("Connecting to 10.42.0.62:1234...");
if let Err(e) = socket
    .connect(embassy_net::IpEndpoint::new(
        IpAddress::v4(10, 42, 0, 62),
        1234,
      ))
      .await
{
    info!("connect error: {:?}", e);
    continue;
}
```

On top of that, both IP addresses - sender and receiver - have to be present in the same network. Only by default, they appear locally as two distinct network interfaces, which can not directly establish a connection to each other. To fix that, the interfaces have to be linked virtually by creating a [network bridge](https://wiki.archlinux.org/title/Network_bridge). After flashing the applications on their respective microcontrollers, this can be achieved using the command line tool "brctl" like so:

```bash
$ sudo brctl addbr br0
$ sudo ip link set up dev br0
$ sudo brctl addif <INTERFACE_1>
$ sudo brctl addif <INTERFACE_2>
```

As a result, the LED should now blink in regular intervals like in this video:

https://github.com/user-attachments/assets/0107afbf-bf92-4c73-90a6-b8b01d1fb857

The complete code is available here: https://github.com/marvellousmarvolo/ariel-os/tree/network-stack-lerning/examples/tcp-blinky-sender

### Adding Button Support

Previously missing from the implementation was support for a button triggered LED toggle. Luckily, the [Ariel OS documentation](https://github.com/ariel-os/ariel-os/blob/main/book/src/application.md#obtaining-peripheral-access) offers some hints on how to add input type peripherals by using the `definePeripherals!` macro. Similar to how the LED peripherals were referenced before, buttons can also be made accessible by configuring their respective pins for each board separately.

```rust
use ariel_os::hal::peripherals;

#[cfg(context = "nrf52840dk")]
ariel_os::hal::define_peripherals!(ButtonPeripherals { btn1: P0_11 });

#[cfg(context = "nrf5340dk")]
ariel_os::hal::define_peripherals!(ButtonPeripherals { btn1: P0_23 });
```

The button status - 'high' or 'low' - can then be queried by first defining a GPIO Input object, which in turn offers methods like `is_low()`. To make sure that button presses can be registered distinctly, a timeout of 1 second will be activated after each press.

```rust
let button = Input::new(peripherals.btn1, Pull::Up);

[...]

loop {
    if button.is_low() {

        [...]

        Timer::after(Duration::from_millis(1000)).await;
        toggle = !toggle;
    }
}
```

The complete code is available here: https://github.com/marvellousmarvolo/ariel-os/tree/network-stack-lerning/examples/tcp-blinky-button-sender

## Network Abstraction Layer

When implementing a network stack it is of the utmost importance to provide a clean separation of layers, in order to support different protocols on top of each other. One way of assuring compatibility between modules is to offer a standardized interface such as a so called "Network Abstraction Layer" (NAL). In the context of embedded Rust, crates like [embedded_nal](https://docs.rs/embedded-nal/latest/embedded_nal/) contain the necessary traits that need to be implemented to deliver the desired interoperability of network modules.

Since the embassy_net crate that Ariel OS uses for most of its network features does not natively support embedded_nal, it will have to be implemented manually for applications like MQTT at some point. At the time of writing however, Ariel OS does not yet fully support embedded_nal. One exception being an experimental and only partial (just UDP) adoption of embedded_nal_async for the planned support of CoAP, which can – with some adjustment – be repurposed for other uses as well.

To test the integration of embedded_nal_async, I modified the udp_echo example by adding the aforementioned CoAP-specific traits and utility files as a dependency. All transitive dependency crates of this implementation had to be added as well. Afterwards, a UDP listener could be created like so:

```rust
info!("Listening on UDP:1234...");
let local: SocketAddr = "10.42.0.61:1234".parse().unwrap();
let mut unconnected = match udp_nal::UnconnectedUdp::bind_multiple(socket, local).await {
    Ok(unconnected_udp) => unconnected_udp,
    Err(_) => {
        info!("bind error");
        break;
    }
};
```

The `unconnected` object can then be used to send or receive messages over UDP like below.

```rust
let (n, local, remote) = match unconnected.receive_into(&mut buf).await { ... }

[...]

match unconnected.send(local, remote, &buf[..n]).await { ...}
```

In the near future, a complete adoption of embedded_nal and embedded_nal_async is planned.

The complete code is available here: https://github.com/marvellousmarvolo/ariel-os/tree/network-stack-lerning/examples/embedded-nal-async-example

## MQTT-SN Basics

Besides the very popular main edition of the MQTT protocol ([currently version 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)) there is also a sister version which is intended for sensor networks and therefore appropriately named [MQTT-SN](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=66091). It is very comparable to MQTT 5 in structure and function but simpler and offers some additional functionality like connectionless sending. It is especially interesting for the current state of Ariel OS because it can use UDP (amongst others) instead of TCP and could therefore be implemented on top of the existing embedded_nal_async example.

MQTT-SN can interface with existing MQTT infrastructure by bridging the communication over a so called "gateway" that translates between the SN-clients and the broker.

![image](https://github.com/user-attachments/assets/6d95f3fa-95b9-44a6-a2e1-df919a9e92c7)

<sup>Image taken from [MQTT-SN specification, p.5](https://groups.oasis-open.org/higherlogic/ws/public/download/66091/MQTT-SN_spec_v1.2.pdf])</sup>

To test the functionality of MQTT-SN against readily available gateway/broker setups, a rudimentary protocol implementation is needed. According to the specification, the simplest way of achieving this would involve the use of Quality-of-Service level -1, which is exclusive to MQTT-SN and enables sending without prior establishing a connection. The proper message type would then be PUBLISH and must be constructed in the following way:

1. **Length** (1 octet) – length of the whole message in bytes
2. **Message Type** (1 octet) – one of the many message types like PUBLISH encoded in a hexadecimal value
3. **Flags** (1 octet) – options regarding QoS, message retention, last will, etc.
4. **Topic ID** (2 octets) – name or ID of topic on which to publish the data
5. **Message ID** (2 octets) – only relevant for QoS 1 or 2, else 0x0000
6. **Data** (n octets) – the payload to publish

In order to build up the message in an environment without heap allocation, a buffer with sufficient size has to be made available first. Only then can the contents be assembled quasi-dynamically. After separately encoding all required strings, numbers and flags as u8 integers, they are then placed into the buffer in the correct order like so:

```rust
// PUBLISH = length, msg_type, flags, topic_id, msg_id, data
let message = [length, msg_type, flags, 0, topic_id, 0, msg_id];

for i in 0..7 {
    send_buf[i] = message[i];
}
for i in 0..data.len() {
    send_buf[7 + i] = data[i];
}
```

Since the length of the message can be calculated exactly, the buffer will only be accessed up until this index when sending.

```rust
match unconnected.send(local, remote, &send_buf[..length as usize]).await{
    Ok(()) => {
        info!("Sent message");
    }
    Err(_) => {
        info!("write error");
        break;
    }
}
```

Unlike in the UDP example before, the MQTT message will this time not be sent as a reaction to a previous trigger message, but continuously try to reach the specified host on it's own. For this to work it is very important to **deactivate the firewall on the host system** so that the message can be received. After starting up ArielOS and setting up the network as usual, the MQTT message should be receivable by listening on the destination port with `netcat -u -l -p 1883`.

## MQTT Broker and Gateway Config

One of the most popular and easiest to configure MQTT brokers is [mosquitto](https://projects.eclipse.org/projects/iot.mosquitto), which is therefore readily available on multiple platforms like Linux, Windows and MacOS. After installation it can be easily started on a custom port by running `mosquitto -p 1885`.

Luckily the software also comes bundled with very simple publisher and subscriber clients which can be used for testing while the broker is running. For example:

`mosquitto_sub -t 'tt' -p 1883` 

`mosquitto_pub -t 'tt' -p 1883 -m 'hello world'`

These tools are very simple CLI implementations and can be used with brokers other than mosquitto as well.

To interface correctly with the MQTT-SN protocol, mosquitto relies on additional gateway software, though. Luckily, there are numerous options, one of which is a project called [Paho](https://projects.eclipse.org/projects/iot.paho). Albeit relatively popular, there seems to be [only one project](https://github.com/eclipse-paho/paho.mqtt-sn.embedded-c) in the Paho family that explicitly supports MQTT-SN, which then unfortunately turned out to be not particularly well maintained. While the initial setup worked (despite of the lacking documentation in crude english), publishing with QoS -1 caused implausible errors which made me consider alternative solutions.

[HiveMQ Edge](https://github.com/hivemq/hivemq-edge) is another very feature rich broker-gateway assembly with MQTT-SN support. Besides the commercial release they also offer a free to use version that can be comfortably deployed via docker. Sadly, activating MQTT-SN specific features is not only tedious as it requires building a new docker image each time the config changes, but also error prone since the process crashes on certain message types. As it turned out, the error is [a known bug](https://github.com/hivemq/hivemq-edge/issues/716) that at the time of writing still has to be fixed, which is why I had to seek out yet another alternative.

In the end, [EMQX](https://github.com/emqx/emqx) seemed to be the most mature of the MQTT brokers/gateways I tested. It can also be deployed very easily with the following command:

```sh
$ docker run -d --name emqx \
  -p 1883:1883 \
  -p 1884:1884/udp \
  -p 8083:8083 \
  -p 8084:8084 \
  -p 8883:8883 \
  -p 18083:18083 \
  emqx:latest
```

Please note the explicit mapping of **UDP port 1884** which is the default port for the MQTT-SN interface, that has to be activated manually via the UI once the deployment has finished. After logging in to `http://localhost:18083/` with the default username `admin` and password `public`, the MQTT-SN specific settings can be found under `Management -> Extensions -> Gateways -> MQTT-SN`. Under `Predefined Topic List` a Topic with ID 1 and short name `tt` can be created which is accessible as soon as the UDP listener on Port 1884 has been activated.

Starting the `mosquitto_sub` as described above and the Ariel OS `mqtt-sn-example` as a corresponding publisher will then result in a transmission of the MQTT-SN encoded message ("Hello world") via UDP to the gateway, where it is translated into generic MQTT and then passed on to the subscriber.


## Packet Parsing and Serialization

After successfully establishing a test setup with a functioning broker, the development of a client prototype was now ready to begin. The first step in designing a such a program that is compliant with the MQTT-SN specification was to enable the systematic serialization and deserialization of packets. Since the packets have to be handled in a generalized way, I first decided to subdivide them in three parts: 

1. The Header, which is defined by the specification as a combination of the total message length and the Message Type.
2. The Message Variable Part (MVP), which contains all fields with a predefined length specific to a Message Type (except for the payload).
3. The Payload, which is a context sensitive field of variable length only present in some Message Types.

By structuring the MQTT-SN messages in this manner, each message type can be handled equally to a degree despite containing different fields. Especially the Header, that contains metadata essential to decoding a message, becomes easily addressable this way.

On the basis of the aforementioned message decomposition, I therefore tried modelling the necessary steps for both derialization and deserialization in the flowchart below.

![Flowchart SerDe](https://github.com/user-attachments/assets/10907520-ef45-4231-832e-4dd01ab186a4)

Serialization is generally the more straightforward process of the two, as one can start by assembling already unencoded information as Rust structs. Since the Header contains the message length, which can only be calculated in the end, the Message Type and a potential Payload have to be determined first. Depending on the total length of its components, the Header will then have to be created before everything needs to be encoded in bytes and concatenated.

Naturally, the deserialization process is similar, but essentially reversed. Starting with an encoded byte string, the first part to be read has to be the Header. Since there are two variants - a long and a short form - this has to be identified by a flag in the first byte. Afterwards, the total message length and type can be inferred. Splitting off the MVP and Payload then becomes trivial, but requires some sort of byte string parser to result in structs that can be easily read from by the client.

Because byte parsing is a quite common task, there are already a number of crates providing this functionality readily available. I have reviewed some of the most popular ones regarding their features and compromises and decided to use "[bilge](https://crates.io/crates/bilge)" for the time being. Compared to some of the other options, this crate is actively maintained, offers a simple to use API and provides constructors for byte strings as well as nested structures. On the downside, it does not support fields with arbitrary length and has a fixed byte-endianness, forcing the user to [list attributes in a certain order](https://github.com/hecatia-elegua/bilge/issues/88). These issues have been made aware to the maintainer however and may be addressed in future releases.

The following list contains all of the other crates which have been reviewed. Unfortunately most of them lacked necessary features or suffered from other shortcomings like an overly complex syntax or having been abandoned altogether.
* [nom](https://crates.io/crates/nom)
* [modular bitfield](https://crates.io/crates/modular-bitfield)
* [binrw](https://crates.io/crates/binrw)
* [bit field](https://crates.io/crates/bit_field)
* [bitfields](https://crates.io/crates/bitfields)
* [bitbybit](https://crates.io/crates/bitbybit)
* [binary layout](https://crates.io/crates/binary-layout)
* [protocol](https://crates.io/crates/protocol)
* [packet rs](https://crates.io/crates/packet_rs)
* [bilge](https://crates.io/crates/bilge)

Using bilge, each serializable message part had to be laid out as a struct and then annotated with a maximum size in bits. In addition to some standard types with fixed lengths like bool, u8 or predefined enums, bilge makes use of arbitrary sized integer types that can be directly instantiated, e.g. `u24`. The methods for transforming the struct into bytes and vice versa are then supplied via macros.

As an example, this is what the MVP for the publish Message Type looks like:

```rust
#[bitsize(40)]
#[derive(TryFromBits, DebugBits, PartialEq)]
pub struct Publish {
    /// only relevant in case of QoS levels 1 and 2, otherwise coded 0x0000
    msg_id: u16,
    /// contains the topic id value or the short topic name for which the data is published
    topic_id: u16,
    flags: Flags,
}
```

The polymorphic nature of the Header required some manual intervention, though. Because there are essentially two variations - a long and a short form - they had to be abstracted by being embedded into an overarching "Header" enum. This enum was in turn outfitted with methods delegating every instruction down to its receiving struct. This makes it possible to hide frequent checks behind generic function calls and offer a clean serialization API to the client application.

```rust
#[bitsize(32)]
#[derive(TryFromBits, DebugBits, PartialEq)]
pub struct HeaderLong {
    msg_type: MsgType,
    length: u24,
}

#[bitsize(16)]
#[derive(TryFromBits, DebugBits, PartialEq)]
pub struct HeaderShort {
    msg_type: MsgType,
    length: u8,
}

#[derive(Debug, PartialEq)]
pub enum Header {
    Long(HeaderLong),
    Short(HeaderShort),
}

impl Header {

[...]

    pub fn to_be_bytes(&self) -> [u8; 4] {
        let mut result: [u8; 4] = [0u8; 4];
        match self {
            Header::Long(long) => result.copy_from_slice(&long.value.to_be_bytes()[..4]),
            Header::Short(short) => result.copy_from_slice(&short.value.to_be_bytes()[..2]),
        }
        result
    }
}
```

Since the Payload is not present in all Message Types and bilge does not support fields of variable length, it had to be handled and serialized separately. The data it contains is in all cases string based, therefore it may be represented by a simple `&str` (respectively a `&[u8]`-buffer in combination with an indexed length) where applicable. 

In a final step, all three potential message parts have been assembled into another abstraction layer called "Packet". This is another enum that differentiates between all possible (according to the specification) packet variations and provides context aware delegation to handle the encoding and decoding respectively via pattern matching. The resulting code turned out to be much more verbose than expected, but since to my knowledge no library currently provides all these features at the same time, some effort to fill in the gaps is unavoidable.

```rust
pub enum Packet<'a> {
    Connect {
        header: Header,
        connect: Connect,
        client_id: &'a str,
    },
    ConnAck {
        header: Header,
        conn_ack: ConnAck,
    },
    Publish {
        header: Header,
        publish: Publish,
        data: &'a str,
    },
    Subscribe {
        header: Header,
        subscribe: Subscribe,
        topic: &'a str, // long name, short name, id
    },
    SearchGw {
        // delay sending randomly
        header: Header,
        search_gw: SearchGw,
    },

    [...]

}
```

## Client State Machine

To be fully compliant with the MQTT-SN specification and guide the users behavior while operating the client, there needs to be a way to control which actions are permitted in certain scenarios. The gateway tracks the connection state of each client and therefore only permits valid messages depending on the context. It thus makes sense to provide a similar mechanism for the client side.

As can be seen in the diagram below, the client initially is in the "Disconnected" state. Receiving or publishing messages right away is generally not possible (with the exception of the special Quality-of-Service mode "-1") and requires a previous connection procedure with the gateway. Once this has succeeded, the client transitions into the "Active" state, which enables subscribing to topics, publishing messages, disconnecting, and more advanced functionalities not detailed here. The remaining states (i.e. "Asleep", "Lost", and "Awake") are optional and will be triggered by passive events like timeouts, that need to be set up beforehand.

<img width="877" height="578" alt="image" src="https://github.com/user-attachments/assets/15358907-60a3-46a6-a93d-2ee5b6be1d93" />

<sup>Image taken from [MQTT-SN specification, p.25](https://groups.oasis-open.org/higherlogic/ws/public/download/66091/MQTT-SN_spec_v1.2.pdf])</sup>

Modelling the above-mentioned conduct as code requires the implementation of a state machine. Rust provides a seemingly elegant way of dealing with problems like these with a programming pattern called "Type States". This involves adding a state-property to the struct representing the MQTT-SN client. But instead of adding it as a simple struct attribute which unnecessarily takes up precious memory it is instead embedded into the type itself. By implementing differently typed versions of the struct, each one can have methods specific to this implementation preventing their use in inappropriate states.

```rust
struct MqttSn<State = Disconnected>{
    [...]
    _state: PhantomData<State>
}

[...]

impl MqttSn<Disconnected>{
    pub fn connect(self) -> Self<Active>{
        [...]
        MqttSn{...}
    }
}

impl MqttSn<Active>{
    pub fn disconnect(self) -> Self<Disconnected>{
        [...]
        MqttSn{...}
    }
}
```

Unfortunately, this solution comes with a series of caveats. This pattern always requires to return "Self<...>" whenever changing state, which means in practice that the struct will have to be recreated each time reflecting the new type. So to overwrite the previous version of the struct, all of their relevant properties must then be owned by the new version. This however only works in a deterministic environment, where we are guaranteed to eventually perform a state change. In the current scenario though, we are dependent on the gateway server which may or may not respond to a request issued over the network. Returning an Option or a Result unfortunately does not solve the problem here, since the contained value of "Self" will always be consumed at the end of the method-call due to Rust's ownership model.

This specific issue is well known in asynchronous programming contexts by the term "Cancellation-Unsafety" - or rather by it's opposite "Cancellation-Safety". According to an [article by the Oxide Computer Company](https://rfd.shared.oxide.computer/rfd/400), "a future is cancel-safe if it can be dropped before being completed, without any implications for the rest of the system". So by having the possibility of not proceeding with the state change - e.g. when the request happens to be interrupted by a timeout, or even if it returns a rejection from the broker - the system can not continue when using Type States. To make the application cancel-safe, the state therefore has to be managed in the conventional way, i.e. by introducing a dedicated struct attribute which is checked on each method call.

```rust
enum State {
	#[default]
	Disconnected,
	Active,
}

[...]

fn check_state(&self, state: State) -> Result<(), Error> {
	if self.state != state {
	return Err(Error::InvalidState);
	}
	Ok(())
}
```

Instead of having differently typed variants of the main struct containing only a sensible selection of applicable methods, the state needs to be checked actively according to the calling context. This can be simplified by defining a function like the above `check_state()`, which takes the desired state as an argument and returns an Error whenever some other state is present. The state itself is represented by an Enum with distinct variants and saved in the overarching MqttSn struct. Currently, only two states (namely Disconnected and Active) are available, since the advanced sleep and keepalive mechanisms have not yet been taken into account.

## Adding Concurrency

Up until now, the MQTT-SN client has been built in a non-concurrent, synchronous way: while Ariel OS natively supports spawning multiple tasks via an internal executor, each one of these tasks would then need to maintain it's own MQTT connection and it's own state while reacting to instructions in a linear fashion. Apart from being uneconomical regarding system resources, this setup is also error prone when it comes to processing messages, because there is currently no way of buffering or dynamically reacting to unexpected or urgent MQTT payloads. One example is the keepalive mechanism, which requires the client to send and receive Ping messages in order to signal to the gateway, that it is still connected. Missing out on such a message could result in the client being disconnected involuntarily.

Another useful feature for more complex applications would be to multiplex topic specific messages to different tasks while maintaining the same overarching connection. This would come in handy in case there are several sensors or actuators connected to the same microcontroller, which has independent device specific logic encapsulated in individual tasks. The system would therefore profit from decoupling the sending and reception of messages — which should be centralized — from handling them — which should be done individually.

The caveat of building a truly asynchronous system however is that the tasks need to be able to pass data like payloads and instructions among each other for it to work. Since each task must be able to communicate with the central MQTT-SN messenger bi-directionally, a minimum of two queues per handler is necessary. This results in an immensly increased overall complexity for the client library and requires a complete overhaul of the software architecture.

* keep alive mechanism
* possible to miss PingReq during synchronous message handling
* -> need to decouple handling from message reception
* useful to operate multiple clients over the same connection at the same time (e.g. controlling different HW actuators/sensors)
* require to multiplex topics to different clients at the same time and identify message affiliation
* complex internal messaging system, consisting of bi-directional queues and independent asynchronous tasks 


Unit Tests on Ariel OS https://github.com/ariel-os/ariel-os/blob/main/book/src/testing.md,

pros/cons of different bitfield libraries https://hecatia-elegua.github.io/blog/no-more-bit-fiddling/

NAT timeout 120s => bridge networking, broker with host config, keepalive < 120s

sudo cat /proc/sys/net/ipv4/netfilter/ip_conntrack_udp_*

sudo sysctl -w net.ipv4.ip_forward=1 (edited)


```
docker run -d \
  --name homeassistant \
  --privileged \
  --restart=unless-stopped \
  -e TZ=Europe/Berlin \
  -v /home/<USER>/.home_assistant:/config \
  -v /run/dbus:/run/dbus:ro \
  --network=host \
  ghcr.io/home-assistant/home-assistant:stable
```