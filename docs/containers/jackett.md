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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2423" onclick="CopyToClipboard('tag2423');return false;" class="tag-decoration">release</div><div id="tag23893" onclick="CopyToClipboard('tag23893');return false;" class="tag-decoration">release-7c6abeb</div><div id="tag14085" onclick="CopyToClipboard('tag14085');return false;" class="tag-decoration">release-0.25.257</div><div id="tag9664" onclick="CopyToClipboard('tag9664');return false;" class="tag-decoration">release-v0</div><div id="tag5259" onclick="CopyToClipboard('tag5259');return false;" class="tag-decoration">release-v0.25</div><div id="tag6266" onclick="CopyToClipboard('tag6266');return false;" class="tag-decoration">release-v0.25.257</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/7c6abebdf4f6774259b79d550df9fb8659a6014d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51282591197" target="_blank">2026-12-23 08:05:26</a></td></tr>
<tr><td><div id="tag16350" onclick="CopyToClipboard('tag16350');return false;" class="tag-decoration">testing</div><div id="tag18243" onclick="CopyToClipboard('tag18243');return false;" class="tag-decoration">testing-18f9e57</div><div id="tag20800" onclick="CopyToClipboard('tag20800');return false;" class="tag-decoration">testing-0.25.257</div><div id="tag24250" onclick="CopyToClipboard('tag24250');return false;" class="tag-decoration">testing-v0</div><div id="tag29391" onclick="CopyToClipboard('tag29391');return false;" class="tag-decoration">testing-v0.25</div><div id="tag28087" onclick="CopyToClipboard('tag28087');return false;" class="tag-decoration">testing-v0.25.257</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/18f9e57fe918bffb2a18276a4a933902f2612d06" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51377817941" target="_blank">2026-12-23 16:09:27</a></td></tr>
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
