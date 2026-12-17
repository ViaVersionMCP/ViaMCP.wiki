
# Setup

This guide explains how to integrate **ViaMCP** into your Minecraft client. It covers dependency configuration, source code integration, ViaMCP initialization, Netty pipeline modification, and protocol selection.

Before proceeding, make sure you have an existing MCP client project and basic knowledge of Java and Minecraft networking.

## 1. Add Dependencies

First, add the required Via\* libraries to your project dependencies using IntelliJ IDEA or Eclipse.

All required JAR files are included in the repository's `libraries/` directory.

| Library | Project |
| --- | --- |
| `ViaVersion-[ver]-downgraded.jar` | [ViaVersion](https://github.com/ViaVersion/ViaVersion) |
| `ViaBackwards-[ver]-downgraded.jar` | [ViaBackwards](https://github.com/ViaVersion/ViaBackwards) |
| `ViaRewind-[ver]-downgraded.jar` | [ViaRewind](https://github.com/ViaVersion/ViaRewind) |

Add all three JAR files to your project's classpath and ensure they are available at both compile time and runtime.

## 2. Add ViaMCP Source Code

Next, copy the source files from the version directory corresponding to your Minecraft client.

The repository provides separate implementations for supported client versions:

* `v1.8.x/` – Minecraft 1.8.x
* `v1.12.x/` – Minecraft 1.12.x
* `v1.21.x/` – Minecraft 1.21.x

> [!IMPORTANT]
> If you are targeting a version other than Minecraft 1.8.x or 1.12.2, you may need to modify the source code to match your client's class names, method signatures, and mappings.

For reference, you can find class and method mappings for other major Minecraft versions in [ViaForge](https://github.com/ViaVersion/ViaForge).

> [!NOTE]
> Some Java source files may have missing imports. If you encounter compilation errors related to unresolved classes, add the necessary imports manually.

### Java Compatibility

**ViaVersion 5.0.0 and newer do not support Java 8 by default.**

If your client targets Java 8 and you want to update the Via\* dependencies, you must use Java 8-compatible builds.

You can obtain these builds from the [ViaVersion CI Server](https://ci.viaversion.com/) or generate them yourself using the [ViaForge Java 8 installation guide](https://github.com/ViaVersion/ViaForge/tree/legacy-1.8?tab=readme-ov-file#installation).

Make sure the ViaVersion, ViaBackwards, and ViaRewind versions are compatible with each other.

## 3. Integrate ViaMCP

After adding the dependencies and source files, you need to integrate ViaMCP into your client.

### Main Class

Add the following code to your client's main class (also known as the injection or initialization function):

```java
try {
    ViaMCP.create();

    // Initialize the version slider.
    // Choose one of the following configurations:

    // Top-left aligned slider
    ViaMCP.INSTANCE.initAsyncSlider();

    // Custom position and dimensions
    ViaMCP.INSTANCE.initAsyncSlider(x, y, width, height);
} catch (Exception e) {
    e.printStackTrace();
}
```

For the custom slider configuration:

* `x` – Horizontal position.
* `y` – Vertical position.
* `width` – Slider width (minimum `110`).
* `height` – Slider height (`20` recommended).

If you do not want a version slider, you can omit the `initAsyncSlider()` call.

### NetworkManager

You need to modify two parts of your client's `NetworkManager.java` to integrate ViaMCP correctly.

#### 1. Hook ViaVersion into the Netty Pipeline

Locate the method responsible for creating and connecting the network manager.

Depending on your Minecraft version and mappings, this method may be named:

* `func_181124_a`
* `createNetworkManagerAndConnect`

Alternatively, search for the following `Bootstrap` initialization:

```java
(Bootstrap)((Bootstrap)((Bootstrap)(new Bootstrap())
    .group((EventLoopGroup)lazyloadbase.getValue())
```

Inside this method, locate the vanilla Netty pipeline initialization.

**Minecraft 1.8.x:**

```java
p_initChannel_1_.pipeline()
    .addLast((String)"timeout", (ChannelHandler)(new ReadTimeoutHandler(30)))
    .addLast((String)"splitter", (ChannelHandler)(new MessageDeserializer2()))
    .addLast((String)"decoder", (ChannelHandler)(new MessageDeserializer(EnumPacketDirection.CLIENTBOUND)))
    .addLast((String)"prepender", (ChannelHandler)(new MessageSerializer2()))
    .addLast((String)"encoder", (ChannelHandler)(new MessageSerializer(EnumPacketDirection.SERVERBOUND)))
    .addLast((String)"packet_handler", (ChannelHandler)networkmanager);
```

**Minecraft 1.12.x:**

```java
p_initChannel_1_.pipeline()
    .addLast("timeout", new ReadTimeoutHandler(30))
    .addLast("splitter", new NettyVarint21FrameDecoder())
    .addLast("decoder", new NettyPacketDecoder(EnumPacketDirection.CLIENTBOUND))
    .addLast("prepender", new NettyVarint21FrameEncoder())
    .addLast("encoder", new NettyPacketEncoder(EnumPacketDirection.SERVERBOUND))
    .addLast("packet_handler", networkmanager);
```

After the vanilla pipeline initialization, append the following ViaMCP integration code:

```java
if (p_initChannel_1_ instanceof SocketChannel
        && ViaLoadingBase.getInstance().getTargetVersion().getVersion() != ViaMCP.NATIVE_VERSION) {

    final UserConnection user = new UserConnectionImpl(p_initChannel_1_, true);
    new ProtocolPipelineImpl(user);

    p_initChannel_1_.pipeline().addLast(new MCPVLBPipeline(user));
}
```
> [!WARNING]
> Do not replace or comment out the original vanilla pipeline initialization. The ViaMCP hook must be added immediately after it.

Your final implementation should look similar to the following (Minecraft 1.8.x):

```java
p_initChannel_1_.pipeline()
    .addLast((String)"timeout", (ChannelHandler)(new ReadTimeoutHandler(30)))
    .addLast((String)"splitter", (ChannelHandler)(new MessageDeserializer2()))
    .addLast((String)"decoder", (ChannelHandler)(new MessageDeserializer(EnumPacketDirection.CLIENTBOUND)))
    .addLast((String)"prepender", (ChannelHandler)(new MessageSerializer2()))
    .addLast((String)"encoder", (ChannelHandler)(new MessageSerializer(EnumPacketDirection.SERVERBOUND)))
    .addLast((String)"packet_handler", (ChannelHandler)networkmanager);

if (p_initChannel_1_ instanceof SocketChannel
        && ViaLoadingBase.getInstance().getTargetVersion().getVersion() != ViaMCP.NATIVE_VERSION) {

    final UserConnection user = new UserConnectionImpl(p_initChannel_1_, true);
    new ProtocolPipelineImpl(user);

    p_initChannel_1_.pipeline().addLast(new MCPVLBPipeline(user));
}
```

##### Custom Packet Handling

If you intend to send custom packets through ViaMCP, you must retain the corresponding `UserConnection` instance for later use.

> [!WARNING]
> Do not store this instance in a static variable. Each connection must have its own `UserConnection`, as the instance is also used during server ping operations.

#### 2. Fix Compression Handling

Next, locate the `NetworkManager#setCompressionTreshold` method (the method name may vary depending on your mappings).

At the end of the method, add:

```java
this.channel.pipeline().fireUserEventTriggered(new CompressionReorderEvent());
```

This ensures that the compression handlers are correctly reordered in the Netty pipeline when compression is enabled.

## 4. Version Control

Once ViaMCP has been integrated, you need to provide a way for users to select their desired Minecraft protocol version.

There are two available approaches:

* A dedicated version selector button.
* An in-game version slider.

### Version Selector Button

In your `GuiMainMenu` class, locate the `addSingleplayerMultiplayerButtons()` method and add:

```java
this.buttonList.add(new GuiButton(69, 5, 5, 90, 20, "Version"));
```

Next, locate the `actionPerformed()` method and add:

```java
if (button.id == 69) {
    this.mc.displayGuiScreen(new GuiProtocolSelector(this));
}
```

Clicking the button will open the ViaMCP protocol selector.

### Version Slider

Alternatively, you can use ViaMCP's built-in asynchronous version slider.

Add the following code to your GUI initialization method:

```java
this.buttonList.add(ViaMCP.INSTANCE.getAsyncVersionSlider());
```

The slider allows users to switch between supported protocol versions directly from the GUI.

## Next Steps

After completing the integration, build and launch your client to verify that ViaMCP initializes correctly and can establish connections using different protocol versions.

If you encounter problems, double-check your dependency versions, Netty pipeline configuration, and initialization order.

For additional information, visit the [ViaMCP GitHub repository](https://github.com/ViaVersionMCP/ViaMCP).