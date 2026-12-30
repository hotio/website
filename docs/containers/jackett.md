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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6309" onclick="CopyToClipboard('tag6309');return false;" class="tag-decoration">release</div><div id="tag18828" onclick="CopyToClipboard('tag18828');return false;" class="tag-decoration">release-659e202</div><div id="tag2232" onclick="CopyToClipboard('tag2232');return false;" class="tag-decoration">release-0.25.360</div><div id="tag16691" onclick="CopyToClipboard('tag16691');return false;" class="tag-decoration">release-v0</div><div id="tag13422" onclick="CopyToClipboard('tag13422');return false;" class="tag-decoration">release-v0.25</div><div id="tag25853" onclick="CopyToClipboard('tag25853');return false;" class="tag-decoration">release-v0.25.360</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/659e202a40541bba4873059965353890cf4733ee" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52715448483" target="_blank">2026-12-30 08:51:13</a></td></tr>
<tr><td><div id="tag14965" onclick="CopyToClipboard('tag14965');return false;" class="tag-decoration">testing</div><div id="tag9695" onclick="CopyToClipboard('tag9695');return false;" class="tag-decoration">testing-4db8d53</div><div id="tag23858" onclick="CopyToClipboard('tag23858');return false;" class="tag-decoration">testing-0.25.360</div><div id="tag29450" onclick="CopyToClipboard('tag29450');return false;" class="tag-decoration">testing-v0</div><div id="tag14915" onclick="CopyToClipboard('tag14915');return false;" class="tag-decoration">testing-v0.25</div><div id="tag29233" onclick="CopyToClipboard('tag29233');return false;" class="tag-decoration">testing-v0.25.360</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/4db8d5311e2ea676151993667d802243a9774bac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52715449690" target="_blank">2026-12-30 08:51:14</a></td></tr>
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
