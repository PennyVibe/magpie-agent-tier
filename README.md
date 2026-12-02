# Agent Service Tier

Set `service_tier` on OpenAI Responses requests in Magpie for selected agents and models. This is a dependency-free gateway middleware package that follows the Magpie v0.1.5234 middleware API.

## Install

Install the plugin on the Magpie gateway where you want the rule to run.

```sh
magpie plugin add github:PennyVibe/magpie-agent-tier
```

For a Docker gateway, run the same command inside the container. Replace `magpie` after `docker exec` if your container has a different name.

```sh
docker exec magpie magpie plugin add github:PennyVibe/magpie-agent-tier
```

From a local copy, run `magpie plugin add ./magpie-agent-tier` from the parent directory, or pass the absolute path as seen by the gateway.

## Configure

In Magpie, open **Settings → Plugins → Installed**, find **Agent Service Tier**, and save your rules under **Options**. The package supplies this example for the editor. Until you save options, it leaves requests unchanged.

```json
{
  "agents": ["codex", "alma"],
  "models": {
    "codex/gpt-6.2-sol": "ultrafast",
    "codex/gpt-6.2-astra": "fast"
  },
  "agentModels": {
    "alma": {
      "codex/gpt-6.2-sol": "fast"
    },
    "openclaw": {
      "codex/gpt-6.2-sol": "fast"
    }
  }
}
```

- Rules apply only when `ctx.protocol === 'responses'`. The origin agent is `ctx.caller?.agent ?? ctx.agent`, including for forwarded requests. Models match the original `ctx.model` before provider routing or renaming, not `body.model`. Agent and model keys are exact and case-sensitive.
- `agentModels` has the shape `{ "originAgent": { "originalModel": "tier" } }`. An exact own-property agent/model entry takes precedence over shared `agents` + `models` rules. It works independently of the shared agent list and even without shared rules.
- `fast` and `priority` both write `priority`; `ultrafast` writes `ultrafast`. A valid tier replaces any existing `service_tier`.
- An exact `agentModels` entry set to `passthrough` leaves the entire request unchanged, including any existing `service_tier`, and blocks the shared rule. An invalid explicit tier (including `null` or `undefined`) also leaves the request unchanged and blocks fallback, preventing an accidental boost via the shared rule.
- When no exact override exists, shared rules require an exact own entry for `ctx.model` in `models`. List names in `agents` to opt in individual origin agents, or set `"agents": ["*"]` to apply the shared rules to all agents with a non-empty origin agent name using the listed models. Only the literal `*` in the shared `agents` array has wildcard meaning.
- Inherited mapping keys and arrays used as maps are ignored. A malformed `agentModels` map or per-agent model map counts as absent, so shared rules can still apply. Shared rules continue to accept only `fast`, `priority`, and `ultrafast`.
- In this example, Alma overrides Sol to Fast, while OpenClaw gets Sol Fast even though `openclaw` is outside `agents`. These tier choices are examples only. Other shared matches retain Sol Ultrafast and Astra Fast.

Magpie and the upstream route must preserve `service_tier` for it to be sent. To verify the example values directly, use an untranslated Responses transport that supports the configured tier and preserves the field. Protocol translation or gateway tier settings can change the outbound value. Unmatched requests and other APIs pass through unchanged.

## Verify

Send a Responses request matching an override or shared rule. Open its details in Magpie and inspect **Sent** for the outbound `service_tier`. With the example above, Codex using `codex/gpt-6.2-sol` gets `ultrafast`; Alma or OpenClaw using the same model gets `priority`. Codex or Alma using `codex/gpt-6.2-astra` gets shared `priority`; OpenClaw has no Astra rule. Use a route that supports the configured tier and preserves the field. The upstream provider determines which tier actually serves the request.

## Migrate from a single-file install

Copy the old plugin's Options. Disable or remove the single-file plugin before enabling this package on the same gateway, then save the copied Options on the new entry. Run the verification steps for a matching request.

## 中文速览

在要应用规则的 Magpie 网关安装本地项目目录，通过「设置 → 插件 → 已安装 → Options」保存上方 JSON。未保存配置时，请求保持原样。从单文件版本迁移时，先复制旧配置并停用旧插件，再启用新版并保存配置。

- 规则仅作用于 `ctx.protocol === 'responses'` 的请求。原始发起端取 `ctx.caller?.agent ?? ctx.agent`，因此转发请求按来源匹配；模型取路由或重命名前的 `ctx.model`，不取 `body.model`。Agent 和模型名均区分大小写，必须完全一致。
- `agentModels` 的结构为 `{ "原始发起端": { "原始模型名": "档位" } }`。Agent 和模型两层自有属性精确命中时，优先于共享的 `agents` + `models` 规则；不要求 Agent 在共享列表中，也不依赖共享规则存在。
- `fast` 和 `priority` 都写入 `priority`，`ultrafast` 写入 `ultrafast`；有效档位会覆盖已有的 `service_tier`。精确覆盖值为 `passthrough` 时，整个请求保持原样，包括已有档位，并阻止共享规则生效。显式覆盖值无效（包括 `null` 或 `undefined`）时也保持原样且不回退，避免共享规则意外提升档位。
- 缺少精确覆盖条目时，共享规则要求 `ctx.model` 精确匹配 `models` 的自有属性。可在 `agents` 中按名称启用指定的来源 Agent，也可设置 `"agents": ["*"]`，让共享规则适用于使用所列模型且来源名称非空的所有 Agent。只有共享 `agents` 数组中的字面量 `*` 具有通配含义。
- 映射忽略继承属性和数组。格式错误的 `agentModels` 或 Agent 模型映射视为不存在，仍可回退共享规则。共享档位继续仅接受 `fast`、`priority`、`ultrafast`。
- 上方示例保留共享 Agent `codex`、`alma`，共享 Sol Ultrafast、Astra Fast；新增 Alma Sol Fast 和 OpenClaw Sol Fast。`openclaw` 不在共享 Agent 列表中，展示独立覆盖能力；档位选择仅供示例。

出站路由需要支持并保留 `service_tier`。直接核验上述示例值时，应使用未经协议转换、支持对应档位且保留该字段的 Responses 传输路径。网关档位设置或协议转换可能改变实际发出的值。通过请求详情的 **Sent** 检查：示例中 Codex 的 Sol 应为 `ultrafast`，Alma 和 OpenClaw 的 Sol 应为 `priority`；Codex 和 Alma 的 Astra 使用共享 `priority`，OpenClaw 没有 Astra 规则。实际上游服务档位由提供方决定。

## Development

Run `npm test` with Node.js to check the request hook. See the pinned [gateway middleware documentation](https://github.com/yetone/magpie/blob/v0.1.5234/docs/subsystems/gateway-middleware.md) and [Magpie reference](https://github.com/yetone/magpie/blob/v0.1.5234/docs/reference.md#gateway-middleware).

Licensed under the [MIT License](LICENSE).
