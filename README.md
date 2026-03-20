# zabbix-media-max-messenger

За основу взят официальный media type для Telegram. Переработано под Max. Настройка типовая, никакой разницы.

В тележке валидация ответа была сделана по людски `if (this.request.getStatus() !== 200 || !CParamValidator.isType(response.ok, 'boolean') || response.ok !== true)`,
но max в response возращает обратно отправленное сообщение, без статуса, поэтому `Logger.log(Logger.INFO, 'Message sent successfully. Message ID: ' + (response.message.body.mid || 'unknown'));`.

`disable_link_preview` не работает ни true, ни false. Что не удивительно, с такой то докой.

