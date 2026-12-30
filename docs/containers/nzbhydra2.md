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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27476" onclick="CopyToClipboard('tag27476');return false;" class="tag-decoration">release</div><div id="tag11958" onclick="CopyToClipboard('tag11958');return false;" class="tag-decoration">release-19af9ec</div><div id="tag16386" onclick="CopyToClipboard('tag16386');return false;" class="tag-decoration">release-9.7.0</div><div id="tag29234" onclick="CopyToClipboard('tag29234');return false;" class="tag-decoration">release-v9</div><div id="tag7213" onclick="CopyToClipboard('tag7213');return false;" class="tag-decoration">release-v9.7</div><div id="tag2251" onclick="CopyToClipboard('tag2251');return false;" class="tag-decoration">release-v9.7.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/19af9ec9b58620b71017acb175b017653cd74356" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52729328666" target="_blank">2026-12-30 10:18:14</a></td></tr>
<tr><td><div id="tag23150" onclick="CopyToClipboard('tag23150');return false;" class="tag-decoration">testing</div><div id="tag10374" onclick="CopyToClipboard('tag10374');return false;" class="tag-decoration">testing-33a39aa</div><div id="tag2839" onclick="CopyToClipboard('tag2839');return false;" class="tag-decoration">testing-9.7.0</div><div id="tag1312" onclick="CopyToClipboard('tag1312');return false;" class="tag-decoration">testing-v9</div><div id="tag15608" onclick="CopyToClipboard('tag15608');return false;" class="tag-decoration">testing-v9.7</div><div id="tag24554" onclick="CopyToClipboard('tag24554');return false;" class="tag-decoration">testing-v9.7.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/33a39aaf71fa0b4740ec37796ad47747ec110fd6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52729345353" target="_blank">2026-12-30 10:18:20</a></td></tr>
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
