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
<tr><td><div id="tag19875" onclick="CopyToClipboard('tag19875');return false;" class="tag-decoration">nightly</div><div id="tag27018" onclick="CopyToClipboard('tag27018');return false;" class="tag-decoration">nightly-8b2dee8</div><div id="tag26799" onclick="CopyToClipboard('tag26799');return false;" class="tag-decoration">nightly-28776f444715ed400eccca54b4ea0c5e668dc359</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/8b2dee8fca403b206d7dd6547754744c6074e311" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/49089951491" target="_blank">2026-12-13 08:58:02</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag7003" onclick="CopyToClipboard('tag7003');return false;" class="tag-decoration">release</div><div id="tag5692" onclick="CopyToClipboard('tag5692');return false;" class="tag-decoration">release-4d11868</div><div id="tag26366" onclick="CopyToClipboard('tag26366');return false;" class="tag-decoration">release-5.0.0</div><div id="tag19898" onclick="CopyToClipboard('tag19898');return false;" class="tag-decoration">release-v5</div><div id="tag22843" onclick="CopyToClipboard('tag22843');return false;" class="tag-decoration">release-v5.0</div><div id="tag29009" onclick="CopyToClipboard('tag29009');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/4d11868f19664741ff7cd875167fbdf2c6c547ce" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/48772191444" target="_blank">2026-12-11 11:20:43</a></td></tr>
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
