### A business card can link between user to user...

http://git.animation-genius.com:3002/api/link

**- Accept link request**

router.post(/accept_link_request): 

- remove linker from link_request_list.
- add each other to linked_list.
- response success to client.
- client tell rtc-server what happen about linker.
- rtc-server push new data to linker.

**'/qrcode'** GET => (qrcode: string) : Card[]

http://git.animation-genius.com:3002/api/link/qrcode

**'/requestLink'** POST => (target_user_id: string, user_id: string) : UpdateWriteOps

http://git.animation-genius.com:3002/api/link/requestLink
