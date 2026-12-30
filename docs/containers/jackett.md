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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17161" onclick="CopyToClipboard('tag17161');return false;" class="tag-decoration">release</div><div id="tag14244" onclick="CopyToClipboard('tag14244');return false;" class="tag-decoration">release-33aa9f8</div><div id="tag19343" onclick="CopyToClipboard('tag19343');return false;" class="tag-decoration">release-0.25.360</div><div id="tag21375" onclick="CopyToClipboard('tag21375');return false;" class="tag-decoration">release-v0</div><div id="tag14562" onclick="CopyToClipboard('tag14562');return false;" class="tag-decoration">release-v0.25</div><div id="tag1653" onclick="CopyToClipboard('tag1653');return false;" class="tag-decoration">release-v0.25.360</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/33aa9f8c8322133b82ff29e2de1a247c45d33f14" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52854325742" target="_blank">2026-12-30 22:35:59</a></td></tr>
<tr><td><div id="tag25701" onclick="CopyToClipboard('tag25701');return false;" class="tag-decoration">testing</div><div id="tag32646" onclick="CopyToClipboard('tag32646');return false;" class="tag-decoration">testing-4db8d53</div><div id="tag17513" onclick="CopyToClipboard('tag17513');return false;" class="tag-decoration">testing-0.25.360</div><div id="tag13101" onclick="CopyToClipboard('tag13101');return false;" class="tag-decoration">testing-v0</div><div id="tag18731" onclick="CopyToClipboard('tag18731');return false;" class="tag-decoration">testing-v0.25</div><div id="tag5230" onclick="CopyToClipboard('tag5230');return false;" class="tag-decoration">testing-v0.25.360</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/4db8d5311e2ea676151993667d802243a9774bac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52715449690" target="_blank">2026-12-30 08:51:14</a></td></tr>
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
