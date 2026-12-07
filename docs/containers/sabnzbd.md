---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag19003" onclick="CopyToClipboard('tag19003');return false;" class="tag-decoration">nightly</div><div id="tag15638" onclick="CopyToClipboard('tag15638');return false;" class="tag-decoration">nightly-1afa486</div><div id="tag3117" onclick="CopyToClipboard('tag3117');return false;" class="tag-decoration">nightly-650e06f3e897551063f14847385e1751339b22fb</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/1afa4861ac896af7119f808033c2eee774c8c302" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47725905666" target="_blank">2026-12-07 00:58:19</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13357" onclick="CopyToClipboard('tag13357');return false;" class="tag-decoration">release</div><div id="tag21542" onclick="CopyToClipboard('tag21542');return false;" class="tag-decoration">release-db3b1f9</div><div id="tag10230" onclick="CopyToClipboard('tag10230');return false;" class="tag-decoration">release-5.1.3</div><div id="tag19994" onclick="CopyToClipboard('tag19994');return false;" class="tag-decoration">release-v5</div><div id="tag27291" onclick="CopyToClipboard('tag27291');return false;" class="tag-decoration">release-v5.1</div><div id="tag2628" onclick="CopyToClipboard('tag2628');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/db3b1f9756ba22f2283942e5d193963c1a61781b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47557513205" target="_blank">2026-12-05 19:05:10</a></td></tr>
<tr><td><div id="tag7128" onclick="CopyToClipboard('tag7128');return false;" class="tag-decoration">testing</div><div id="tag29327" onclick="CopyToClipboard('tag29327');return false;" class="tag-decoration">testing-110f3ca</div><div id="tag28482" onclick="CopyToClipboard('tag28482');return false;" class="tag-decoration">testing-5.2.0RC3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/110f3ca6954129979d72f19957d541a9b26168a7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47557518699" target="_blank">2026-12-05 19:05:13</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
