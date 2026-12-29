---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18383" onclick="CopyToClipboard('tag18383');return false;" class="tag-decoration">release</div><div id="tag3386" onclick="CopyToClipboard('tag3386');return false;" class="tag-decoration">release-90240f9</div><div id="tag31578" onclick="CopyToClipboard('tag31578');return false;" class="tag-decoration">release-9.6.0</div><div id="tag28858" onclick="CopyToClipboard('tag28858');return false;" class="tag-decoration">release-v9</div><div id="tag23018" onclick="CopyToClipboard('tag23018');return false;" class="tag-decoration">release-v9.6</div><div id="tag15437" onclick="CopyToClipboard('tag15437');return false;" class="tag-decoration">release-v9.6.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/90240f9f9a0c331cd7b3a542455f58ee3ddfdfc3" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52620266540" target="_blank">2026-12-29 21:44:01</a></td></tr>
<tr><td><div id="tag20800" onclick="CopyToClipboard('tag20800');return false;" class="tag-decoration">testing</div><div id="tag28126" onclick="CopyToClipboard('tag28126');return false;" class="tag-decoration">testing-ba2f2a4</div><div id="tag15575" onclick="CopyToClipboard('tag15575');return false;" class="tag-decoration">testing-9.6.0</div><div id="tag1579" onclick="CopyToClipboard('tag1579');return false;" class="tag-decoration">testing-v9</div><div id="tag21114" onclick="CopyToClipboard('tag21114');return false;" class="tag-decoration">testing-v9.6</div><div id="tag2017" onclick="CopyToClipboard('tag2017');return false;" class="tag-decoration">testing-v9.6.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/ba2f2a4e0d2825a89a8f3748fe3c7af796b7c0ab" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52620275448" target="_blank">2026-12-29 21:44:05</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
