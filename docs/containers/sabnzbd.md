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
<tr><td><div id="tag12144" onclick="CopyToClipboard('tag12144');return false;" class="tag-decoration">nightly</div><div id="tag31379" onclick="CopyToClipboard('tag31379');return false;" class="tag-decoration">nightly-fcfb7fc</div><div id="tag23968" onclick="CopyToClipboard('tag23968');return false;" class="tag-decoration">nightly-19cd194ce9ac7d929d0dbb0c054ca268a14c91ed</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/fcfb7fcf2b9e1decdeecef623c124eb418b35825" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48416073735" target="_blank">2026-12-09 22:03:45</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9710" onclick="CopyToClipboard('tag9710');return false;" class="tag-decoration">release</div><div id="tag14791" onclick="CopyToClipboard('tag14791');return false;" class="tag-decoration">release-3ae8124</div><div id="tag15417" onclick="CopyToClipboard('tag15417');return false;" class="tag-decoration">release-5.1.3</div><div id="tag15273" onclick="CopyToClipboard('tag15273');return false;" class="tag-decoration">release-v5</div><div id="tag6924" onclick="CopyToClipboard('tag6924');return false;" class="tag-decoration">release-v5.1</div><div id="tag30586" onclick="CopyToClipboard('tag30586');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/3ae8124c2e57db2b8285d589bc0c66a884331eeb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48416073590" target="_blank">2026-12-09 22:03:45</a></td></tr>
<tr><td><div id="tag13918" onclick="CopyToClipboard('tag13918');return false;" class="tag-decoration">testing</div><div id="tag32024" onclick="CopyToClipboard('tag32024');return false;" class="tag-decoration">testing-02735c6</div><div id="tag31596" onclick="CopyToClipboard('tag31596');return false;" class="tag-decoration">testing-5.2.0RC4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/02735c6e7b2058f72a0312be006b5b299df5330c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48416073303" target="_blank">2026-12-09 22:03:45</a></td></tr>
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
