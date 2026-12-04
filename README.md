# 跨境样品演示台的供电兼容与分段交付

使用 Node.js 24 和 npm。设备标识、工况和往来订单均为本地合成资料。

## 现场资料

`groups` 给出供电总容量和整组/逐口测量类型。 `sets` 给出适用地区与声明可协商的档位，不含任何设备控制电气指令。 `powerWire` 的 `negotiated` 来自握手，`loaded` 是台架观测，`groupDraw` 仅有合计。 `visits` 描述试用和附件是否能分开完成。 `deskWire` 的归还只证明值班员拿到该件，不保证台架试完。

`adapters` 是台面实际插接登记，`stage-start` 指柜台已经交到用户手中的阶段，`withdrawn` 未等同物理收回。两端 `at` 用同一演练时标。

## 本地设备通讯

合成设备可在不同终端独立运行。同一资料可拆成各自的 JSON 文件，保留所需的来件流。默认监听 127.0.0.1 的临时端口，启动时输出端口 JSON。第二个参数可指定本地端口。

    node tools/device-station.mjs inputs.json
    npm test

从 GET /events 读取来件，以 stream 标明资料顶层的数组名。after 是已读取条数，从 0 开始，limit 为本页最多读多少条。该端点返回 stream、items、next、complete。items 每项有 offset 和原 event。偏移用于重复读取，不是设备动作号或时间。

向 POST /commands 发送 JSON，包含请求 id 和 data。替身把原始来件输出到标准输出，用 HTTP 202 及同一个 id 回复 received。这只是传输收讫；设备实况和动作结果以各业务来件为准。

## 后续办理的合成资料

jointArrivals 的 after 仅见于 replays。两条后续分别与 same-window 现场资料对照，使用到 23 的实际来件，并保持两笔试用同时在同一个可用端口区域提出办理。labProfiles 是现场合成实验的相容配置事实，真实拿到设备仍要用各自的 loaded 和 stage-start。后续二选一不会同时发生。到期后实际交还才能使在用物件承接下个请求。
