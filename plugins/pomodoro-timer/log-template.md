<%*
const emoji = log.mode == 'WORK' ? log.finished ? '🍅' : '🟡' : '☕';
tR = `- ${emoji}(pomodoro::${log.mode}): (begin:: ${log.begin.format(
                    'YYYY-MM-DD HH:mm',
                )}) - (end:: ${log.end.format('YYYY-MM-DD HH:mm')}) (⏱️(duration:: ${
                    log.duration
                }m) / (session:: ${
                    log.session
                }m) | 🆔(sessionId::${id}))`;
%>
