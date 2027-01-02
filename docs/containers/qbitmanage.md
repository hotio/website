---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag29585" onclick="CopyToClipboard('tag29585');return false;" class="tag-decoration">nightly</div><div id="tag28087" onclick="CopyToClipboard('tag28087');return false;" class="tag-decoration">nightly-7e94a5f</div><div id="tag13350" onclick="CopyToClipboard('tag13350');return false;" class="tag-decoration">nightly-56b61239ddde25e3c1b4dbff719501470bc79add</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/7e94a5f707c0f16036d90947220cbcef223d2b64" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/53248680404" target="_blank">2027-01-02 04:32:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9564" onclick="CopyToClipboard('tag9564');return false;" class="tag-decoration">release</div><div id="tag25936" onclick="CopyToClipboard('tag25936');return false;" class="tag-decoration">release-3450f85</div><div id="tag24114" onclick="CopyToClipboard('tag24114');return false;" class="tag-decoration">release-5.0.0</div><div id="tag25342" onclick="CopyToClipboard('tag25342');return false;" class="tag-decoration">release-v5</div><div id="tag22940" onclick="CopyToClipboard('tag22940');return false;" class="tag-decoration">release-v5.0</div><div id="tag32635" onclick="CopyToClipboard('tag32635');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/3450f85fb57cebcf5550a67443181b02b88a721a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/53117474073" target="_blank">2027-01-01 09:10:22</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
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
