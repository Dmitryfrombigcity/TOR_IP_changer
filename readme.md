### Использование TOR PROXY.
>The default SOCKS proxy port for Tor is 9050 for the standalone Tor service, and 9150 for the Tor Browser bundle. 
> Both listen on 127.0.0.1 (localhost) by default.

У меня исторически стоял browser, поэтому сервис не ставил, и в данном скрипте учитывал его. 
Однако ничто не мешает использовать сервис по аналогии.

Мне понравился [Zen Browser](https://zen-browser.app/), который позволяет запускать одновременно копии браузера
с различными профилями. Один из которых может запускаться через прокси.

Для управления IP адресом, а точнее всей Tor Proxy схемой используется Control Port.
>The Tor Control Port is a specific port used by the Tor daemon to listen for connections from Tor
> controller applications.

> ... port 9051(9151) is commonly used as the default for the Tor Control Port.

Выходной IP будет меняться при
- при невозможности произвести соединение
- при истечении интервала
  [ссылка](https://stackoverflow.com/questions/6216653/how-to-let-tor-change-ip-automatically)
  >You could modify "/etc/tor/torrc" or in "path/to/your/torbrowser/Data/Tor/torrc" to cycle proxies faster:  
  MaxCircuitDirtiness NUM  
  Feel free to reuse a circuit that was first used at most NUM seconds ago, but never attach a new stream to a circuit
  that is too old. (Default: 10 minutes)

- отсылкой `NEWNYM`  в  Control Port
  [ссылка](https://stackoverflow.com/questions/1969958/how-to-change-the-tor-exit-node-programmatically-to-get-a-new-ip/33726166#33726166).  

Именно последний способ и используется в скрипте.  
### Реализация.
Для этого в `torrc` надо добавить, что соответствует пустому паролю.  
```
HashedControlPassword 16:D14CC89AD7848B8C60093105E8284A2D3AB2CF3C20D95FECA0848CFAD2
```
Так же проверьте наличие следующих пакетов:
- curl
- nc

При необходимость поставьте их:  
```commandline
sudo apt install -y curl netcat 
```
Скопируйте скрипт `torip`  в папку `~/.local/bin/`.  
Сделайте его запускаемым:
```commandline
chmode a+x torip
```
### Запускайте и получайте новый IP:  
<img width="743" height="357" alt="torip" src="https://github.com/user-attachments/assets/9cfe9b32-3e3e-4762-b7d3-a63856647fc5" />


