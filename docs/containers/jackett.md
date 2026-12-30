---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25017" onclick="CopyToClipboard('tag25017');return false;" class="tag-decoration">release</div><div id="tag14337" onclick="CopyToClipboard('tag14337');return false;" class="tag-decoration">release-2468e47</div><div id="tag21087" onclick="CopyToClipboard('tag21087');return false;" class="tag-decoration">release-0.25.350</div><div id="tag22525" onclick="CopyToClipboard('tag22525');return false;" class="tag-decoration">release-v0</div><div id="tag20188" onclick="CopyToClipboard('tag20188');return false;" class="tag-decoration">release-v0.25</div><div id="tag25809" onclick="CopyToClipboard('tag25809');return false;" class="tag-decoration">release-v0.25.350</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/2468e4728cee80ef8bf6f2be0999633477e08231" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52514791808" target="_blank">2026-12-29 11:52:43</a></td></tr>
<tr><td><div id="tag23888" onclick="CopyToClipboard('tag23888');return false;" class="tag-decoration">testing</div><div id="tag16414" onclick="CopyToClipboard('tag16414');return false;" class="tag-decoration">testing-4db8d53</div><div id="tag11917" onclick="CopyToClipboard('tag11917');return false;" class="tag-decoration">testing-0.25.360</div><div id="tag27409" onclick="CopyToClipboard('tag27409');return false;" class="tag-decoration">testing-v0</div><div id="tag16951" onclick="CopyToClipboard('tag16951');return false;" class="tag-decoration">testing-v0.25</div><div id="tag21225" onclick="CopyToClipboard('tag21225');return false;" class="tag-decoration">testing-v0.25.360</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/4db8d5311e2ea676151993667d802243a9774bac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52715449690" target="_blank">2026-12-30 08:51:14</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
