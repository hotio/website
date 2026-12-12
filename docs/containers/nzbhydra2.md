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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21055" onclick="CopyToClipboard('tag21055');return false;" class="tag-decoration">release</div><div id="tag18546" onclick="CopyToClipboard('tag18546');return false;" class="tag-decoration">release-c7f8834</div><div id="tag5209" onclick="CopyToClipboard('tag5209');return false;" class="tag-decoration">release-9.4.0</div><div id="tag27030" onclick="CopyToClipboard('tag27030');return false;" class="tag-decoration">release-v9</div><div id="tag27079" onclick="CopyToClipboard('tag27079');return false;" class="tag-decoration">release-v9.4</div><div id="tag28081" onclick="CopyToClipboard('tag28081');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/c7f8834af15e4b8d6b382bd4a8d30a03f8fdbb8c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48972371024" target="_blank">2026-12-12 12:08:10</a></td></tr>
<tr><td><div id="tag370" onclick="CopyToClipboard('tag370');return false;" class="tag-decoration">testing</div><div id="tag9402" onclick="CopyToClipboard('tag9402');return false;" class="tag-decoration">testing-7ee7209</div><div id="tag31043" onclick="CopyToClipboard('tag31043');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag30535" onclick="CopyToClipboard('tag30535');return false;" class="tag-decoration">testing-v9</div><div id="tag30131" onclick="CopyToClipboard('tag30131');return false;" class="tag-decoration">testing-v9.4</div><div id="tag23484" onclick="CopyToClipboard('tag23484');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/7ee7209de9e8ff1c7a3266c197018299621b905d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48972374311" target="_blank">2026-12-12 12:08:12</a></td></tr>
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
