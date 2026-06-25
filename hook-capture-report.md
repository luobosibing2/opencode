# Hook Capture Report

## Run Summary

- Provider: `micu/glm-5.2`
- Base URL: `https://www.micuapi.ai/v1`
- API key handling: supplied via `MICUAPI_KEY` environment variable; no key was written to config or hook artifacts.
- Main real-model prompt: asked `glm-5.2` to run `pwd` through a shell tool, then return `HOOK_REAL_DONE`.
- Command-path prompt: ran `spellcheck` through `opencode run --command spellcheck` to trigger `command.execute.before`.
- Compaction path: started local server on `127.0.0.1:4099` and called `POST /session/:sessionID/summarize` with `micu/glm-5.2`.
- Field refresh prompt: after narrowing non-secret redaction, asked `glm-5.2` to return `HOOK_FIELD_REFRESH_DONE` to capture ordinary token-count fields as actual values.

## Hook Artifact Counts

| Hook / artifact | Entries |
| --- | ---: |
| `config.json` | 4 |
| `event.json` | 775 |
| `dispose.json` | 3 |
| `chat.message.json` | 3 |
| `chat.params.json` | 11 |
| `chat.headers.json` | 11 |
| `permission.ask.json` | missing |
| `command.execute.before.json` | 1 |
| `tool.execute.before.json` | 4 |
| `tool.execute.after.json` | 4 |
| `shell.env.json` | 4 |
| `experimental.chat.messages.transform.json` | 8 |
| `experimental.chat.system.transform.json` | 11 |
| `experimental.provider.small_model.json` | 3 |
| `experimental.session.compacting.json` | 1 |
| `experimental.compaction.autocontinue.json` | missing |
| `experimental.text.complete.json` | 4 |
| `tool.definition.json` | 98 |
| `hook-types.manifest.json` | 24 lines |
| `hook-types.ts` | 114 lines |

## Hook Field Shapes

说明：下面的 `input` / `output` 字段来自本次真实运行生成的 JSON artifacts；标注“类型声明”的字段来自 [hook-types.ts](hook-types.ts#L1)，但本次没有实际触发或没有在 payload 中出现。

| Hook / artifact | Observed `input` fields | Observed `output` / returned fields |
| --- | --- | --- |
| `config.json` | `$schema`, `agent`, `mode`, `plugin`, `command`, `provider.micu.*`, `permission`, `reference`, `mcp`, `tools`, `plugin_origins`, `username` | no return payload |
| `event.json` | `event.id`, `event.type`, `event.properties.*` | no return payload |
| `dispose.json` | no input payload | no return payload |
| `chat.message.json` | `sessionID`, `agent`, `model.providerID`, `model.modelID` | `message.id`, `message.role`, `message.sessionID`, `message.time.created`, `message.agent`, `message.model.providerID`, `message.model.modelID`, `parts[].id`, `parts[].type`, `parts[].text`, `parts[].messageID`, `parts[].sessionID` |
| `chat.params.json` | `sessionID`, `agent`, `model.*`, `provider.*`, `message.*` | `temperature`, `maxOutputTokens`, `options`; 类型声明还允许 `topP`, `topK` |
| `chat.headers.json` | `sessionID`, `agent`, `model.*`, `provider.*`, `message.*` | `headers` |
| `permission.ask.json` | missing runtime artifact; 类型声明为 `Permission` input | missing runtime artifact; 类型声明为 `status` |
| `command.execute.before.json` | `command`, `sessionID`, `arguments` | `parts[].type`, `parts[].text` |
| `tool.execute.before.json` | `tool`, `sessionID`, `callID` | `args.command`, `args.description`; `args` 是 tool-specific object |
| `tool.execute.after.json` | `tool`, `sessionID`, `callID`, `args.command`, `args.description` | `title`, `output`, `metadata.output`, `metadata.exit`, `metadata.description`, `metadata.truncated` |
| `shell.env.json` | `cwd`, `sessionID`, `callID` | `env` |
| `experimental.chat.messages.transform.json` | `{}` | `messages[].info.role`, `messages[].info.time.*`, `messages[].info.agent`, `messages[].info.model.*`, `messages[].info.id`, `messages[].info.sessionID`, `messages[].info.summary`, `messages[].parts[]` |
| `experimental.chat.system.transform.json` | `sessionID`, `model.*` | `system[]` |
| `experimental.provider.small_model.json` | `provider.id`, `provider.name`, `provider.env[]`, `provider.options.baseURL`, `provider.options.apiKey`, `provider.source`, `provider.models.glm-5.2.*` | no `model` was returned in this run; 类型声明允许 `model` |
| `experimental.session.compacting.json` | `sessionID` | `context[]`; 类型声明还允许 `prompt` |
| `experimental.compaction.autocontinue.json` | missing runtime artifact; 类型声明为 `sessionID`, `agent`, `model`, `provider`, `message`, `overflow` | missing runtime artifact; 类型声明为 `enabled` |
| `experimental.text.complete.json` | `sessionID`, `messageID`, `partID` | `text` |
| `tool.definition.json` | `toolID` | `description`, `parameters`; trigger site also seeds `jsonSchema`, but this run's summarized output did not expose a stable nested `jsonSchema` shape |

### Observed Event Types

`event.json` captured these `event.type` values: `session.created`, `session.next.agent.switched`, `session.next.model.switched`, `message.updated`, `message.part.updated`, `session.updated`, `session.status`, `session.diff`, `message.part.delta`, `session.idle`, `command.executed`, `session.compacted`.

## Actual Payload Examples

说明：这里是从本次 artifacts 直接抽出的真实 payload 样例，格式固定为 `{ "input": {...}, "output": {...} }`。`config`、`provider`、`tool.definition.parameters` 这类大对象只保留代表性真实摘录；完整原始对象在同名 `.json` artifact 中。

### Lifecycle Hooks

```json
{
  "config.json": {
    "input": {
      "$schema": "https://opencode.ai/config.json",
      "plugin": ["file:///Users/chengyizhou/code/opencode/testhook.ts"],
      "provider": {
        "micu": {
          "npm": "@ai-sdk/openai-compatible",
          "name": "MicuAPI",
          "options": {
            "baseURL": "https://www.micuapi.ai/v1",
            "apiKey": "[REDACTED]"
          },
          "models": {
            "glm-5.2": {
              "name": "GLM-5.2",
              "temperature": true,
              "tool_call": true
            }
          }
        }
      },
      "command": {
        "spellcheck": {
          "description": "spellcheck all markdown file changes",
          "template": "Look at all the unstaged changes to markdown (.md, .mdx) files, pull out the lines that have changed, and check for spelling and grammar errors."
        }
      },
      "mcp": {},
      "tools": {
        "github-triage": false,
        "github-pr-search": false
      },
      "username": "chengyizhou"
    }
  },
  "dispose.json": {
    "input": {}
  },
  "event.json": {
    "input": {
      "event": {
        "id": "evt_ef9aee08e001A8Q8U5D1b52QJV",
        "type": "command.executed",
        "properties": {
          "name": "spellcheck",
          "sessionID": "ses_10651c66affeybrYBlA3UuED20",
          "arguments": "",
          "messageID": "msg_ef9aea7fb001IfC9Jfdyk391xl"
        }
      }
    }
  }
}
```

### Chat Hooks

```json
{
  "chat.message.json": {
    "input": {
      "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
      "model": {
        "providerID": "micu",
        "modelID": "glm-5.2"
      }
    },
    "output": {
      "message": {
        "id": "msg_efcc8e65d001wBGECdRdA3S30u",
        "role": "user",
        "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
        "time": {
          "created": 1782357485149
        },
        "agent": "build",
        "model": {
          "providerID": "micu",
          "modelID": "glm-5.2"
        }
      },
      "parts": [
        {
          "type": "text",
          "text": "\"Answer exactly: HOOK_FIELD_REFRESH_DONE\"",
          "messageID": "msg_efcc8e65d001wBGECdRdA3S30u",
          "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
          "id": "prt_efcc8e66600154W6Eec6n0VIV4"
        }
      ]
    }
  },
  "chat.params.json": {
    "input": {
      "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
      "agent": "build",
      "model": {
        "id": "glm-5.2",
        "status": "active",
        "name": "GLM-5.2",
        "providerID": "micu",
        "capabilities": {
          "temperature": true,
          "toolcall": true,
          "input": {
            "text": true,
            "audio": false,
            "image": false,
            "video": false,
            "pdf": false
          },
          "output": {
            "text": true,
            "audio": false,
            "image": false,
            "video": false,
            "pdf": false
          }
        }
      },
      "provider": {
        "id": "micu",
        "name": "MicuAPI",
        "options": {
          "baseURL": "https://www.micuapi.ai/v1",
          "apiKey": "[REDACTED]"
        },
        "source": "config"
      },
      "message": {
        "role": "user",
        "agent": "build",
        "id": "msg_efcc8e65d001wBGECdRdA3S30u",
        "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc"
      }
    },
    "output": {
      "maxOutputTokens": 32000,
      "options": {}
    }
  },
  "chat.headers.json": {
    "input": {
      "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
      "agent": "build",
      "model": {
        "id": "glm-5.2",
        "providerID": "micu"
      },
      "provider": {
        "id": "micu",
        "name": "MicuAPI",
        "options": {
          "baseURL": "https://www.micuapi.ai/v1",
          "apiKey": "[REDACTED]"
        }
      },
      "message": {
        "id": "msg_efcc8e65d001wBGECdRdA3S30u",
        "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc"
      }
    },
    "output": {
      "headers": {}
    }
  }
}
```

### Command, Tool, And Shell Hooks

```json
{
  "command.execute.before.json": {
    "input": {
      "command": "spellcheck",
      "sessionID": "ses_10651c66affeybrYBlA3UuED20",
      "arguments": ""
    },
    "output": {
      "parts": [
        {
          "type": "text",
          "text": "Look at all the unstaged changes to markdown (.md, .mdx) files, pull out the lines that have changed, and check for spelling and grammar errors."
        }
      ]
    }
  },
  "tool.execute.before.json": {
    "input": {
      "tool": "bash",
      "sessionID": "ses_1065294ffffevHB9i1fndi4gUF",
      "callID": "019ef9adb9ac338b6e4ad5f4599c4a9b"
    },
    "output": {
      "args": {
        "command": "pwd",
        "description": "Print working directory"
      }
    }
  },
  "tool.execute.after.json": {
    "input": {
      "tool": "bash",
      "sessionID": "ses_1065294ffffevHB9i1fndi4gUF",
      "callID": "019ef9adb9ac338b6e4ad5f4599c4a9b",
      "args": {
        "command": "pwd",
        "description": "Print working directory"
      }
    },
    "output": {
      "title": "Print working directory",
      "metadata": {
        "output": "/Users/chengyizhou/code/opencode/opencode\n",
        "exit": 0,
        "description": "Print working directory",
        "truncated": false
      },
      "output": "/Users/chengyizhou/code/opencode/opencode\n"
    }
  },
  "shell.env.json": {
    "input": {
      "cwd": "/Users/chengyizhou/code/opencode/opencode",
      "sessionID": "ses_1065294ffffevHB9i1fndi4gUF",
      "callID": "019ef9adb9ac338b6e4ad5f4599c4a9b"
    },
    "output": {
      "env": {}
    }
  }
}
```

### Experimental Hooks

```json
{
  "experimental.chat.messages.transform.json": {
    "input": {},
    "output": {
      "messages": [
        {
          "info": {
            "role": "user",
            "time": {
              "created": 1782305352470
            },
            "agent": "build",
            "model": {
              "providerID": "micu",
              "modelID": "glm-5.2"
            },
            "id": "msg_ef9ad6b16001V9fp77Nflakh2Q",
            "sessionID": "ses_1065294ffffevHB9i1fndi4gUF"
          },
          "parts": [
            {
              "type": "text",
              "text": "\"Please use a shell/bash tool to run pwd, then answer exactly: HOOK_REAL_DONE\"",
              "id": "prt_ef9ad6b18001oyp3R35cVqPlHJ",
              "sessionID": "ses_1065294ffffevHB9i1fndi4gUF",
              "messageID": "msg_ef9ad6b16001V9fp77Nflakh2Q"
            }
          ]
        }
      ]
    }
  },
  "experimental.chat.system.transform.json": {
    "input": {
      "sessionID": "ses_1065294ffffevHB9i1fndi4gUF",
      "model": {
        "id": "glm-5.2",
        "status": "active",
        "name": "GLM-5.2",
        "providerID": "micu"
      }
    },
    "output": {
      "system": [
        "You are a title generator. You output ONLY a thread title. Nothing else.\n\n<task>\nGenerate a brief title that would help the user find this conversation later.\n\nFollow all rules ..."
      ]
    }
  },
  "experimental.provider.small_model.json": {
    "input": {
      "provider": {
        "id": "micu",
        "name": "MicuAPI",
        "env": [],
        "options": {
          "baseURL": "https://www.micuapi.ai/v1",
          "apiKey": "[REDACTED]"
        },
        "source": "config",
        "models": {
          "glm-5.2": {
            "id": "glm-5.2",
            "status": "active",
            "name": "GLM-5.2",
            "providerID": "micu"
          }
        }
      }
    },
    "output": {}
  },
  "experimental.session.compacting.json": {
    "input": {
      "sessionID": "ses_10651c66affeybrYBlA3UuED20"
    },
    "output": {
      "context": []
    }
  },
  "experimental.text.complete.json": {
    "input": {
      "sessionID": "ses_103371a29ffeprnDcEFC7RnHzc",
      "messageID": "msg_efcc8e795001xVsLNQoz1dWuPp",
      "partID": "prt_efcc8febd00173ZZO9KFmK2nWK"
    },
    "output": {
      "text": "HOOK_FIELD_REFRESH_DONE"
    }
  }
}
```

### Tool Definition Hook

```json
{
  "tool.definition.json": {
    "input": {
      "toolID": "bash"
    },
    "output": {
      "description": "Executes a given bash command in a persistent shell session with optional timeout, ensuring proper handling and security measures.\n\nBe aware: OS: darwin, Shell: zsh\n\nAll command...",
      "parameters": {
        "fields": {
          "command": {
            "ast": {
              "~effect/Schema": "~effect/Schema",
              "annotations": {
                "description": "The command to execute"
              },
              "_tag": "String"
            }
          },
          "timeout": {
            "ast": {
              "~effect/Schema": "~effect/Schema",
              "annotations": {
                "description": "Optional timeout in milliseconds"
              },
              "_tag": "Union"
            }
          },
          "workdir": {
            "ast": {
              "~effect/Schema": "~effect/Schema",
              "annotations": {
                "description": "The working directory to run the command in. Defaults to the current directory. Use this instead of 'cd' commands."
              },
              "_tag": "Union"
            }
          },
          "description": {
            "ast": {
              "~effect/Schema": "~effect/Schema",
              "annotations": {
                "description": "Clear, concise description of what this command does in 5-10 words. Examples:\nInput: ls\nOutput: Lists files in current directory\n\nInput: git status\nOutput: Shows working tree st..."
              },
              "_tag": "String"
            }
          }
        },
        "ast": {
          "~effect/Schema": "~effect/Schema",
          "_tag": "Objects"
        }
      }
    }
  }
}
```

### Declared But Not Captured In This Run

```json
{
  "permission.ask.json": {
    "input": {
      "type": "Permission"
    },
    "output": {
      "status": "ask | deny | allow"
    },
    "runtime": "missing artifact; no plugin.trigger(\"permission.ask\", ...) call was observed in this source tree"
  },
  "experimental.compaction.autocontinue.json": {
    "input": {
      "sessionID": "string",
      "agent": "string",
      "model": "Model",
      "provider": "Provider",
      "message": "Message",
      "overflow": "number"
    },
    "output": {
      "enabled": "boolean"
    },
    "runtime": "missing artifact; explicit summarize did not enter auto-continue branch"
  }
}
```

## Verified Runtime Evidence

- `tool.execute.before.json` captured `bash` tool calls, including `pwd`, `git diff --name-only`, and markdown-diff checks.
- `tool.execute.after.json` captured corresponding shell results.
- `command.execute.before.json` captured the `spellcheck` command with generated text parts.
- `experimental.session.compacting.json` captured compaction input for `ses_10651c66affeybrYBlA3UuED20`.
- `chat.params.json` / `chat.headers.json` captured `micu/glm-5.2` request context with `apiKey` redacted.
- `event.json` captured session, message, tool, text delta, and compaction-related events.

## Gaps

- `permission.ask` is declared in `@opencode-ai/plugin` but this source tree does not contain a `plugin.trigger("permission.ask", ...)` call. Permission activity appears on the event bus as `permission.asked`, not through this v1 plugin hook.
- `experimental.compaction.autocontinue` is declared and has a trigger site, but the explicit summarize run used here did not enter the auto-continue branch, so no artifact was produced.

## Safety Checks

- Final artifact scan found no literal API key, `Authorization:` header, or bearer-token-like value in hook output files.
- `testhook.ts` now redacts fields matching API key, authorization, token, secret, password, credential, and cookie patterns.
